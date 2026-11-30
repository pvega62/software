# Gestion des versions et politique de modification

> Le chemin v1, la version du contrat datée, qui est mise en œuvre sans préavis, ainsi que les quatre règles qui empêchent le client de rencontrer des problèmes.

Deux numéros décrivent cet API ; ils répondent à des questions différentes.

| Numéro | Valeur | Réponse |
|---|---|---|
| Chemin principal | `/v1` | À quelle génération de contrat le URL correspond-il ? |
| Version du contrat | `2026.11.0` | Quelle révision de cette génération lisez-vous ? |

Le chemin ne change que lorsque une demande ou une réponse présente un problème. La version du contrat change à chaque mise à jour, et la plupart des mises à jour sont des ajouts.

## Ce qui est mis en œuvre sans nouvelle version majeure…

Ces modifications sont incluses dans la section `v1` et atteignent un client qui ne consulte jamais le journal des modifications.

| Modification | Impact sur le client |
|---|---|
| Nouvel point de terminaison | Aucun |
| Nouveau champ de requête optionnel | Aucun |
| Nouveau champ de réponse | Aucun, si le client ignore les clés inconnues |
| Nouvelle erreur `type` URI | Aucun, si le client utilise un ensemble de clés connu et fait appel à une solution de remplacement |
| Nouveau paramètre de requête avec une valeur par défaut | Aucun |

## Ce qui nécessite une modification `/v2`

| Changement | Pourquoi cela provoque des problèmes ? |
|---|---|
| Suppression ou renommage d’un champ | Le lecteur perd la valeur déjà stockée dans ce champ |
| Rendre un champ obligatoire | Les requêtes fonctionnelles commencent à échouer |
| Réduction du type de données (par exemple, de l’entier à la chaîne de caractères) | Le moteur de traitement des données rejette les données reçues |
| Ajout d’une valeur à une liste définie par l’utilisateur (enum) | Le client rencontre une situation qu’il n’a jamais anticipée |
| Modification du code d’état pour le même résultat | La logique de réessai s’active sur une mauvaise branche de traitement |
| Modification d’un chemin de fichier | Tous les liens web stockés deviennent inutilisables |

La ligne concernant les valeurs énumérées est celle que les équipes manquent souvent de prendre en compte. Un client qui écrit « `switch (status)` » à la place des six valeurs « `AnimalStatus` » et ajoute une septième valeur perturbe le fonctionnement de la plateforme lorsqu’elle introduit de nouveaux états. Il faut donner à la branche « `default` » un comportement normal, plutôt que de générer une exception.

## Quatre règles pour un client fiable

1. **Gérer les codes d’état inconnus.** Les enregistrer dans les logs, afficher un message d’échec générique et continuer le fonctionnement du système.
2. **Effectuez le branchement sur `type`, et non sur `detail`.** L’URI de l’erreur est un identifiant stable ([errors](https://pvega62.github.io/software/fr/docs/platform-api/errors.md)).
3. **Gérer un code d'état inconnu.** Le consigner dans le journal des événements, afficher un message d'erreur générique et continuer à exécuter le programme.
4. **Faites figurer la version du contrat dans votre ensemble de tests.** Une différence entre les versions apparaîtra alors comme une échec de test, et non comme un rapport client.

La règle 4 coûte une ligne dans un projet de gestion continue du code (Continuous Integration – CI). Récupérez le contrat et comparez-le. `info.version` Si la valeur affichée diffère de la valeur fixe (« pinned value »), la compilation échoue. Une personne lit alors délibérément le rapport de différences («diff») généré par ce processus.

## Mises à l’obsolescence

Un champ prévu pour être supprimé continue de fonctionner pendant la période annoncée. La plateforme publie la date de suppression sur le portail des développeurs avant l’ouverture de cette période.

Ce contrat ne contient pas de en-tête de réponse de type `Deprecation` ou `Sunset` à ce jour. Planifiez l’ajout d’un fichier de suivi des modifications (changelog) au lieu d’une telle en-tête, et abonnez-vous aux notes de version à l’adresse `https://developers.bludhavenpets.com`.

La suppression n’a lieu que lors d’un changement majeur dans la structure du système. Un champ marqué comme « obsolète » (deprecated) ne peut être supprimé qu’à ce moment-là. `v1` Les réponses restent valables jusqu’à… `v2` ships.

## Vérification de l'étape de génération atteinte

Le portail de sandbox rapporte le contrat qu’il gère.

```bash
curl https://sandbox.bludhaven-pets.workers.dev/health
```

```json
{
  "status": "ok",
  "contract": "static/openapi/bludhaven-pets.yaml",
  "operations": 24,
  "secured": 19,
  "live_holds": 0
}
```

Un corps de texte listant 24 opérations décrit la génération en cours. Un nombre faible d’opérations indique une mise en œuvre obsolète, ce qui doit être vérifié en premier lorsque une opération documentée retourne la valeur `404`.

## Guides connexes

- [Détails des erreurs et problèmes](https://pvega62.github.io/software/fr/docs/platform-api/errors.md) – Les URI stables (`type`) sur lesquels les clients se connectent.
- [Demandes de test](https://pvega62.github.io/software/fr/docs/platform-api/test-requests.md) – Les trois cibles ainsi que la version du contrat que chacune d’elles gère.
- [Référence de l’API interactive](https://pvega62.github.io/software/fr/docs/platform-api/reference.md) : affichez la valeur actuelle de `info.version` dans la console.
