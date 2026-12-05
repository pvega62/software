# Limites de fréquence et mécanisme de récupération

> Les quotas par identifiant d’authentification, l’en-tête “Retry-After” dans les cas de réponse 429, ainsi que le mécanisme de récupération permettant de surmonter les périodes de forte activité.

Une limite de fréquence s’applique à chaque identifiant d’authentification, et non à la connexion elle-même. Dix utilisateurs partageant la même clé API bénéficient de la même quantité de demandes autorisées. Deux clés sur le même serveur n’interagissent jamais avec celles des autres.

## Ce qu’une réponse 429 indique

```http title="429 Trop de demandes"
HTTP/1.1 429 Too Many Requests
content-type: application/problem+json
retry-after: 12
x-ratelimit-remaining: 0

{
  "type": "https://api.bludhavenpets.com/errors/rate-limited",
  "title": "Rate Limited",
  "status": 429,
  "detail": "The credential exceeded its window. Retry in 12 seconds.",
  "instance": "/animals"
}
```

| En-tête          | Signification                          |
|---|---|
| `Retry-After` | Seconde d’attente avant la prochaine tentative |
| `X-RateLimit-Remaining` | Nombre de demandes restantes dans la fenêtre actuelle (indiqué ici par `0`) |

`Retry-After` | Réponse du serveur ; il faut l’respecter plutôt que d’essayer d’estimer le délai d’attente, car une attente fixe peut soit gaspiller du temps, soit empêcher la demande d’être traitée correctement.*

## Quantités de demandes autorisées

| Catégorie d’identifiant d’authentification (Credential class) | Période de validité (Window) | Nombre de demandes autorisées (Requests) |
|---|---|---|
| Clé API | Période de 1 minute (Rolling minute) | 300 |
| Clé de tâche serveur | Minute en cours | 120 |
| Token porteur partenaire | Minute en cours | 120 |
| Token de session d’adoption | Minute en cours | 60 |

Le code d’erreur “429” est considéré comme définitif ; traitez le tableau comme un guide de planification et les en-têtes comme des informations fiables.

## Pourquoi un système atteint-il sa limite de capacité ?

Un système qui met à jour l’inventaire après chaque vente épuise rapidement ses ressources un samedi chargé. Trois habitudes permettent de limiter ce phénomène :

- Une méthode efficace pour éviter les erreurs :
- Le registre `GET /retail/inventory` effectue des demandes (polls) à intervalles réguliers. Chaque fois qu’il est activé (en fonction de l’affichage actuel), son trafic de données augmente.
- Vérifier la mise en cache du catalogue des animaux. Une page d’adoption présentant les mêmes dix profils nécessite une seule requête pour obtenir les données.

## Une méthode de retrait (backoff) efficace

On lit la valeur actuelle de `Retry-After`, on attend ce temps, puis on ajoute une petite valeur aléatoire afin que plusieurs registres ne tentent pas leur demande au même instant.

```javascript title="Node.js"
async function callWithRetry(request, { attempts = 4 } = {}) {
  for (let attempt = 1; attempt <= attempts; attempt += 1) {
    const response = await request();
    if (response.status !== 429) return response;

    const retryAfter = Number(response.headers.get('retry-after') ?? attempt * 2);
    const jitter = Math.floor(Math.random() * 500);
    await new Promise((resolve) => setTimeout(resolve, retryAfter * 1000 + jitter));

    if (attempt === attempts) return response;
  }
}
```

```python title="Python"
import random
import time

import requests


def call_with_retry(request, attempts=4):
    for attempt in range(1, attempts + 1):
        response = request()
        if response.status_code != 429:
            return response
        retry_after = int(response.headers.get("Retry-After", attempt * 2))
        time.sleep(retry_after + random.uniform(0, 0.5))
    return response
```

Les deux boucles retournent toujours la valeur 429 à la fin de leur exécution, plutôt que de provoquer une erreur. Si un registre a épuisé son budget de requêtes, le système doit enregistrer cet échec.

## Essai de réécriture d’une donnée

Un code d’erreur 429 indique que la plateforme a rejeté la demande avant même qu’elle ne soit exécutée. Réessayer est possible pour les cas `GET`, `PUT` et `DELETE`.

Pour le cas `POST`, il est nécessaire d’envoyer d’abord la demande `Idempotency-Key` ; sinon, la réécriture dupliquera simplement la première tentative. Le cas `POST /refunds` nécessite déjà l’envoi des en-têtes appropriés. Il convient donc de les inclure dans toutes les demandes ultérieures pour la même raison.

## Fonctionnement du mode sandbox

Le portail du mode sandbox n’applique aucune limite de nombre de demandes. Il répond à chaque appel, permettant ainsi à l’utilisateur d’explorer la console sans avoir à surveiller un compteur de tentatives. La réponse correspondante au cas `429` est déjà présente dans le contrat de fonctionnement, et elle est ensuite retournée par le portail de production.

Un mode sandbox qui limite lui-même le nombre de tentatives n’apprend rien concernant les mécanismes de récupération en cas d’échec (backoff) ; par conséquent, les deux modes de fonctionnement diffèrent délibérément.

## Guides connexes

- [Erreurs et détails des problèmes](https://pvega62.github.io/software/fr/docs/platform-api/errors.md) : la table de statut qui accompagne ces tentatives de réécriture.
- [Pagination](https://pvega62.github.io/software/fr/docs/platform-api/pagination.md) : une boucle de consultation trop rapide des données est souvent la cause d’un premier échec (code d’erreur 429).
- [Demandes de test](https://pvega62.github.io/software/fr/docs/platform-api/test-requests.md) : les trois cibles concernées et les règles qu’elles appliquent respectivement.
