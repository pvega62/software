# Gérer les webhooks de paiement

> Vérifier la signature d’un webhook de Stripe, répondre rapidement, éviter les doublons dans les livraisons et exécuter les commandes en fonction des événements pertinents.

- **Public cible :** Développeurs disposant d’un processus de paiement et ayant besoin d’un déclencheur fiable pour l’exécution des commandes.
- **Prérequis :** Un point de terminaison de serveur accessible via HTTPS, ainsi que le secret de signature fourni par le tableau de bord de Stripe.
- **Objectif.** Accepter un événement `payment_intent.succeeded`, vérifier sa signature, et exécuter la commande correspondante une seule fois.

À la fin de cette étape, vous aurez un gestionnaire capable de rejeter les données falsifiées et d’enregistrer chaque commande, tout cela dans le cadre du délai de réponse imparti. La vérification de la signature a lieu avant toute logique commerciale.

Fonctionnement : Lorsqu’un objet change d’état, Stripe envoie un webhook.Votre point de terminaison reçoit cet événement, vérifie sa signature et prend les mesures appropriées. Le gestionnaire doit répondre dans le délai imparti ; une réponse lente est considérée comme une livraison échouée et entraîne une tentative de réexpédition.

## Parcours de livraison

Stripe envoie l’événement vers votre point d’arrivée (endpoint) dans les secondes qui suivent le changement de statut. Votre gestionnaire de cet événement (handler) répond par un statut « `2xx` », puis traite l’événement lui-même.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant S as Votre serveur
    participant A as API Stripe
    participant W as gestionnaire de webhook
    C->>S: Submit checkout form
    S->>A: POST /v1/payment_intents
    A-->>S: PaymentIntent and client_secret
    S-->>C: client_secret
    C->>A: Confirm with payment method
    A-->>C: Status requires_action or succeeded
    A->>W: payment_intent.succeeded
    W->>W: Verify signature
    W->>A: 200 OK
    W->>S: Fulfill the order
```

Les étapes numérotées suivent un ordre précis. L’étape 7 montre que l’événement se produit après que le client a déjà vu le résultat, donc le client ne peut pas servir de déclencheur pour l’exécution des actions nécessaires.

## Configurer l’extrémité de connexion

Enregistrez l’extrémité de connexion dans le Panneau de contrôle (Dashboard) sous **Développeurs** → **Webhooks** → **Ajouter une extrémité de connexion** (Add endpoint). Stripe affiche le secret de signature lors de la création de l’extrémité de connexion ; ce secret est également révélé par le Panneau de contrôle par la suite.

| Paramètre | Valeur pour cette étape de la procédure |
|---|---|
| Adresse de l’extrémité de connexion | `https://api.example.com/webhooks/stripe` |
| Événements à envoyer | `payment_intent.succeeded`, `payment_intent.payment_failed`, `charge.refunded` |
| Version de l’API | La version de l’API contre laquelle vous avez écrit votre gestionnaire (handler). |

Un gestionnaire d’événements qui suit tous les événements reçoit le trafic, mais ne le lit pas réellement. Sélectionnez les événements sur lesquels le gestionnaire doit agir, et ajoutez-en d’autres si le code change.

:::note
La version de l’extrémité de connexion peut différer de la version de votre compte. Les événements sont envoyés selon la version définie par l’extrémité de connexion ; veillez donc à consulter la valeur de `api_version` lors de l’enregistrement des données envoyées.
:::

## Lire le corps brut des données reçues

La vérification de la signature nécessite les octets exacts envoyés par Stripe. Si le corps des données est analysé en un objet, les espaces et l’ordre des clés sont modifiés, ce qui entraîne un échec de la vérification de la signature.

```javascript title="server.js"
import express from "express";
import Stripe from "stripe";

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);
const app = express();

// Keep the raw body for the webhook route only.
app.post(
  "/webhooks/stripe",
  express.raw({ type: "application/json" }),
  handleWebhook
);

// Every other route parses JSON.
app.use(express.json());
```

Enregistrez le module de traitement des données brutes avant le module associé à JSON ; sinon, le module associé à JSON consommera le flux de données en premier, ce qui provoquera un corps brut vide et un échec de la signature pour chaque demande.

## Vérifier la signature

Stripe signe chaque livraison à l’aide d’un secret associé à son point de terminaison (endpoint). La signature calculée est ensuite comparée en temps constant.

```javascript title="server.js"
async function handleWebhook(req, res) {
  const signature = req.headers["stripe-signature"];

  let event;

  try {
    event = stripe.webhooks.constructEvent(
      req.body,
      signature,
      process.env.STRIPE_WEBHOOK_SECRET
    );
  } catch (err) {
    console.error("Signature verification failed:", err.message);
    return res.status(400).send(`Webhook error: ${err.message}`);
  }

  res.status(200).json({ received: true });

  await dispatch(event).catch((err) => {
    console.error("Handler failed:", err.message);
  });
}
```

L’appel à `constructEvent` récalcule la signature et rejette tout contenu (payload) dont la date est antérieure à la limite autorisée. Un événement est ensuite retourné. Ces trois vérifications ont lieu avant même que votre code n’ait accès au contenu du payload.

:::danger
Ne faites jamais confiance à un contenu non vérifié : sans cette vérification de signature, quiconque connaît l’adresse du point de terminaison peut déclarer une commande payée ou déclencher un remboursement.
:::

## Répondez avant de commencer à traiter le contenu

Stripe attend environ 20 secondes une réponse. Si le traitement d’une commande prend plus de temps en raison d’une dépendance lente, l’opération échoue et l’événement est réitéré. Une mise à jour analytique dans le même chemin peut aggraver ce risque.

Divisez le traitement des commandes en deux étapes :

1. Dans l’exemple fourni, l’appel à `200` est effectué directement après la réception de la réponse ; déplacez cet appel dans une file d’attente si le traitement prend plus de temps que prévu.
2. Un type d’événement inconnu n’est pas considéré comme une erreur. Stripe ajoute de nouveaux types d’événements au fil du temps, et un gestionnaire qui ne gère pas correctement ces nouveaux types peut entraîner des erreurs.

L’exemple ci-dessous appelle `dispatch` en interne après la réponse. Déplacez cette appel dans une file d’attente lorsque le traitement prend plus de temps que prévu.

```javascript title="dispatch.js"
async function dispatch(event) {
  switch (event.type) {
    case "payment_intent.succeeded":
      return handleSucceeded(event.data.object);
    case "payment_intent.payment_failed":
      return handlePaymentFailed(event.data.object);
    case "charge.refunded":
      return handleRefunded(event.data.object);
    default:
      return;
  }
}
```

Un type d’événement inconnu n’est pas considéré comme une erreur. Stripe ajoute progressivement de nouveaux types d’événements ; un gestionnaire d’événements qui génère une exception pour un type inconnu entraîne l’échec d’une livraison qui aurait pu être effectuée normalement.

## Se réalise exactement une seule fois

Stripe tente à nouveau la livraison d’un événement qui a échoué et peut également envoyer le même événement deux fois si la réponse de l’utilisateur est lente. Votre gestionnaire de cet événement doit être capable de gérer ces duplications.

```javascript title="fulfillment.js"
async function handleSucceeded(intent) {
  const already = await hasProcessed(intent.id);
  if (already) return;

  const orderId = intent.metadata.order_id;
  if (!orderId) {
    console.warn("Missing order_id on intent", intent.id);
    return;
  }

  await markOrderPaid(orderId, intent.id);
  await recordProcessed(intent.id);
}
```

Stockez l’ID de l’événement ou l’ID de l’objet dans un index unique, et autorisez la base de données à rejeter toute seconde tentative d’écriture. Une vérification suivie d’une écriture peut entraîner des conflits lorsqu’ deux livraisons arrivent en même temps ; une contrainte d’unicité empêche ces conflits.

:::tip
Indexez la table de déduplication sur `event.id` pour les événements ponctuels, et sur `object.id` pour les événements liés à l’état de l’objet. Un remboursement génère un événement `charge.refunded` par remboursement. Seul l’ID de l’objet peut être répété pour une nouvelle charge.
:::

## Gérer les événements d'échec

Un paiement qui échoue envoie le code d’erreur `payment_intent.payment_failed`. Lisez ce code et décidez si le client peut récupérer son argent.

```javascript title="failures.js"
async function handlePaymentFailed(intent) {
  const error = intent.last_payment_error;
  const code = error?.decline_code ?? error?.code;

  const recoverable = ["insufficient_funds", "processing_error"];
  const canRetry = recoverable.includes(code);

  await recordDecline(intent.metadata.order_id, code, canRetry);

  if (canRetry) {
    await sendRetryEmail(intent.metadata.order_id);
  }
}
```

Tester l’extrémité de connexion localement : L’outil en ligne de commande de Stripe transmet des événements de test à un serveur local, vous permettant de suivre le processus de livraison sans avoir à déployer le système.

## Tester le point de terminaison en local

L'outil en ligne de commande Stripe transfère les événements de test en temps réel vers un serveur local, ce qui vous permet de suivre une livraison sans avoir à effectuer de déploiement.

```bash
stripe login
stripe listen --forward-to localhost:4242/webhooks/stripe
```

L’outil affiche un secret de signature commençant par `whsec_`. Utilisez cette valeur localement, et utilisez le secret du tableau de bord en production. Ensuite, déclenchez un événement depuis un autre terminal.

```bash
stripe trigger payment_intent.succeeded
```

Le premier terminal affiche l’événement, tandis que le journal du serveur présente les résultats de son traitement. Modifiez la valeur secrète utilisée par l’endpoint en une valeur incorrecte et confirmez que l’endpoint renvoie la valeur `400`, ce qui prouve que la vérification de la signature a été effectuée.

## Diagnostiquer une livraison échouée

| Symptôme | Cause | Solution |
|---|---|---|
| `400` à chaque livraison. | Vérification de la signature a échoué. | Utilisez le secret d’extrémité (endpoint secret). Conservez le corps brut non analysé (raw body unparsed). |
| `400` Après une mise à jour de la bibliothèque | Le parseur a modifié le contenu avant la vérification. | Déplacez le parseur brut avant le parseur JSON. |
| Une livraison se répète | Le gestionnaire des demandes a attendu plus longtemps que prévu. | Répondez d’abord, puis traitez la demande dans un worker. |
| Les journaux de suivi du gestionnaire montrent des doublons | La réponse a dépassé la limite de temps imparti, ou une tentative de réessaye s’est chevauchée avec une autre. | Supprimez les doublons pour les événements récurrents (`object.id`) et pour les événements uniques (`event.id`). |
| Aucune livraison n’a eu lieu | L’adresse de l’extrémité de service échoue au contrôle de santé. | Vérifiez que l’adresse retourne la valeur `2xx` lors d’un test depuis le tableau de bord. |

## Reenvoyer un événement ancien

Le tableau de bord conserve les données des événements et vous permet d'en renvoyer une. Ouvrez **Développeurs** → **Webhooks** → votre point de terminaison → **Événements**, sélectionnez la notification, puis choisissez **Renvoyer**.

Un nouvel envoi de la demande vous permet de tester rapidement les modifications apportées à un traitement des données (« handler ») avec un contenu réel. Retenez le code de réponse : un nouvel envoi qui retourne la valeur `500` échouerait également dans un environnement de production.

## Prochaines étapes

- [Accepter un paiement par carte](https://pvega62.github.io/software/fr/docs/stripe-api/quickstart/accept-a-payment.md) pour l’extrémité de service qui génère ces demandes.
- [Demandes idempotentes](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/idempotency.md) pour les règles de réessaye des appels sortants.
- [Versionnement et mises à jour de l’API](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/versioning.md) pour la version associée à chaque extrémité de service.
- [Documentation des webhooks de Stripe](https://docs.stripe.com/webhooks) pour consulter l’ensemble des événements.
