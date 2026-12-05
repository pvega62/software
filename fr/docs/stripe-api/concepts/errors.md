# Erreurs et tentatives de réémission

> Lisez l’enveloppe d’erreur fournie par Stripe ; séparez les échecs pouvant être réessayés des échecs permanents, et réessayez avec une stratégie de temporisation (backoff) ainsi qu’un identifiant d’idempotence (idempotency key).

Stripe signale un échec en utilisant un code d’état HTTP et une enveloppe d’erreur (JSON). Le code d’état indique la raison de l’échec ; l’enveloppe précise la cause de celui-ci, ainsi que le paramètre à modifier si un champ est en cause.

## L’enveloppe d’erreur

Une demande échouée retourne un objet de type `error`. Les champs présents dépendent de la cause de l’échec.

```json
{
  "error": {
    "type": "card_error",
    "code": "card_declined",
    "decline_code": "insufficient_funds",
    "message": "Your card has insufficient funds.",
    "charge": "ch_3Rsx4dDtWMrPDtgt1",
    "param": "",
    "doc_url": "https://stripe.com/docs/error-codes/card-declined",
    "request_log_url": "https://dashboard.stripe.com/test/logs/req_UQf6XBwBl9yk66"
  }
}
```

| Champs | Fonction |
|---|---|
| `type` | La famille d’erreurs. Elle dirige la branche de gestion des erreurs. |
| `code` | Une raison courte et lisible par les machines, telle que `parameter_invalid_integer`. |
| `decline_code` | La raison de l’erreur sur la carte fournie par l’émetteur, par exemple `insufficient_funds`. |
| `message` | Texte lisible par les humains. Affichez-le au personnel d’assistance, pas aux clients. |
| `param` | Le paramètre de la demande est en cause lorsque l’erreur est liée à un seul champ. |
| `charge` | L’ID de la transaction en cas d’erreur de paiement avec une carte, lorsque celle-ci a bien été effectuée. |
| `doc_url` | Une page qui explique le code d’erreur spécifique. |
| `request_log_url` | L’enregistrement de la demande dans le tableau de bord, qui affiche la demande complète ainsi que la réponse reçue. |

:::note
Enregistrez chaque erreur (`request_log_url`) : cela permet de retracer le chemin le plus court entre le ticket d’assistance et la demande qui a échoué.
:::

## Types d’erreurs

Quatre codes d’erreur (`type`) sont définis sur la plateforme.

| `type` | Signification | Réessayer |
|---|---|---|
| `invalid_request_error` | Un paramètre manque ou est mal formé ; l’objet requis n’existe pas, ou l’utilisateur n’a pas les autorisations nécessaires pour accéder aux données. | Non. Corrigez la demande. |
| `card_error` | L’émetteur de la carte a refusé le paiement ; une authentification est requise. | Dépend du code `decline_code`. |
| `idempotency_error` | L’utilisateur a réutilisé le même identifiant (clé) avec des paramètres différents. | Non. Utilisez un nouvel identifiant. |
| `api_error` | Stripe n’a pas pu traiter la demande de manière valide. | Oui ; il faut alors essayer à nouveau plus tard (avec une stratégie de réessai). |

## Codes d’état

| État | Typique `type` | Cause | Réessai |
|---|---|---|---|
| `400` | `invalid_request_error` | Paramètre mal formé, champ obligatoire manquant, ou combinaison incompatible. | Non |
| `401` | `invalid_request_error` | Clé manquante, révoquée, ou appartenant à un autre compte. | Non |
| `402` | `card_error` | L’émetteur a refusé la transaction. | Dépend de `decline_code` |
| `403` | `invalid_request_error` | La clé ne dispose pas des autorisations nécessaires pour l’accès au ressource. | Non |
| `404` | `invalid_request_error` | L’objet n’existe pas dans ce mode. | Non |
| `409` | `idempotency_error` | Une demande utilisant cette clé est toujours en cours d’exécution. | Oui, après une pause |
| `429` | `rate_limit_error` | La clé a dépassé sa limite de fréquence de demande. | Oui, avec un mécanisme de réessaye (backoff) |
| `500` | `api_error` | Une erreur inattendue s’est produite chez Stripe. | Oui, avec un mécanisme de réessaye (backoff) |
| `502` | `api_error` | Un service en amont a échoué. | Oui, avec un mécanisme de réessaye (backoff) |
| `503` | `api_error` | Stripe est temporairement indisponible. | Oui, avec un mécanisme de réessaye (backoff) |
| `504` | `api_error` | La demande a expiré avant d’être traitée par Stripe. | Oui, avec un mécanisme de réessaye (backoff) |

## Codes de refus

Un `card_error` est accompagné d’un `decline_code`. Ce code indique si une tentative de réessaye peut être efficace.

| `decline_code` | Signification | Réessayer | Action |
|---|---|---|---|
| `insufficient_funds` | Le compte ne peut pas couvrir le montant demandé. | Oui, plus tard | Demandez au client d’utiliser une autre carte ou d’attendre. |
| `expired_card` | La carte a dépassé sa date d’expiration. | Non | Demandez une nouvelle carte au client. |
| `incorrect_cvc` | Le code de vérification (CVC) de la carte ne correspond pas. | Une seule fois | Demandez à nouveau le code au client. |
| `processing_error` | Le réseau n’a pas pu effectuer le paiement. | Oui | Essayez à nouveau après un bref délai. |
| `card_declined` | L’émetteur a refusé le paiement sans donner de raison spécifique. | Non | Demandez une autre méthode de paiement. |
| `authentication_required` | L’émetteur exige la vérification 3D Secure. | Après l’authentification | Effectuez la vérification 3D Secure, puis confirmez à nouveau. |
| `lost_card`, `stolen_card` | L’émetteur a bloqué la carte signalée par le client. | Non | Ne réessayez pas. Transmettez l’affaire à votre équipe de gestion des risques. |

:::warning
Réessayer pour un refus entraîne généralement un nouveau refus et peut augmenter le taux de refus du compte. Ne réessayez que pour les codes indiqués comme “Oui”, et arrêtez de réessayer lorsque le budget alloué est épuisé.
:::

## Définir une politique de réessayes

Ne réessayez que les échecs qui peuvent être résolus lors d’une seconde tentative : les familles de codes `409`, `429` et `5xx`. Espaciez les tentatives en utilisant un algorithme de recul exponentiel (backoff) et une marge d’incertitude (jitter). Limitez le nombre de tentatives.

```javascript title="Node.js"
// Retry only these status codes.
const RETRYABLE = new Set([409, 429, 500, 502, 503, 504]);

async function requestWithRetry(url, options, attempts = 4) {
  for (let attempt = 0; attempt < attempts; attempt++) {
    const response = await fetch(url, options);
    if (response.ok) return response;

    // Stop on a permanent failure, or when the budget runs out.
    if (!RETRYABLE.has(response.status) || attempt === attempts - 1) {
      return response;
    }

    // Wait 500 ms, then 1 s, then 2 s, plus jitter.
    const base = 2 ** attempt * 500;
    const delay = base + Math.random() * 250;
    await new Promise((resolve) => setTimeout(resolve, delay));
  }
}
```

Les tentatives attendent respectivement environ 0,5 seconde, 1 seconde et 2 secondes, plus une marge d’incertitude. Ce schéma permet de se remettre d’une interruption courte sans surcharger l’API.

Associez cette politique à une [clé d’idempotence](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/idempotency.md) pour chaque tentative de type `POST`. Sans elle, une réessaye après une expiration du délai pourrait entraîner des frais supplémentaires.

## Lisez la réponse avant de réessayer

Un fichier `429` contient des en-têtes qui indiquent quand il faut réessayer ; lisez-les plutôt que d’essayer de deviner.

| En-tête          | Signification                          |
|---|---|
| `Retry-After`            | Secondes d’attente avant la prochaine tentative         |
| `Stripe-Rate-Limited-Reason` | Quel limiteur a été déclenché, soit `global-concurrency` soit `endpoint-concurrency` ? |

Un échec avec le code `429` signifie souvent trop de demandes simultanées, et non un nombre total excessif de demandes. Envoyer moins d’appels parallèles résout le problème plus rapidement qu’allonger le temps d’attente entre les tentatives.

## Diagnostiquez l’échec

1. Lisez le fichier `type` et agissez en conséquence : une erreur de type `card_error` nécessite une action de la part de l’utilisateur, tandis qu’une erreur de type `api_error` nécessite une réessaye.
2. Lisez les informations contenues dans `param` pour identifier le problème spécifique (celui représenté par `400`). Corrigez ce champ plutôt que toute la demande en entier.
3. Lisez la ligne `request_log_url`. Vérifiez que Stripe a reçu la demande et examinez le contenu exact de l’envoi (payload).
4. Vérifiez le mode d’exécution de l’opération. Une ligne `404` associée à un objet valide indique souvent qu’il s’agit d’une lecture d’une clé en temps réel ou d’un objet de test.
5. Vérifiez la clé concernée. Une ligne `403` peut également indiquer qu’il s’agit d’une clé restreinte et non accessible sans autorisation.

## Erreurs courantes

| Erreur | Conséquence | Solution proposée |
|---|---|---|
| Réessayer pour chaque valeur de `4xx`. | Les refus sont dupliqués, ce qui entraîne une perte de quotas inutile. | Ne réessayer que pour les valeurs de `409`, `429` et `5xx`. |
| Retard de 1 seconde après une tentative échouée | Réessais synchronisés en cas d’interruption du service | Ajout d’une variation aléatoire (« jitter ») à chaque délai. |
| Essai de répétition sans clé | Chargements dupliqués | Envoyer un `Idempotency-Key` pour chaque `POST`. |
| Afficher `message` aux clients | Confusion ou divulgation de détails internes | Associer `decline_code` à votre propre version du document. |
| Ignorer `request_log_url` | Débogage lent | Enregistrer le lien contenant l’erreur. |

## Prochaines étapes

- Les requêtes [idempotentes](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/idempotency.md) permettent des tentatives de réécriture sécurisées.
- [Points de terminaison pour la pagination et les listes](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/pagination.md) permettant des lectures massives gratuites (`429`).
- [Versionnement et mises à niveau de l’API](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/versioning.md) lorsqu’un changement de schéma perturbe le fonctionnement des appels.
