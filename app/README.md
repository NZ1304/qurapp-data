# app/version.json — nouvelle version d'Illiyun

Lu par l'app à chaque lancement (`src/update/` dans qurapp).

| Champ | Effet |
|---|---|
| `latest` | Dernière version **publiée** sur le store (ex. `2026.6.0`). Une app plus ancienne affiche sur l'accueil « Nouvelle version disponible » avec « Mettre à jour » (refermable, revient 3 jours plus tard). |
| `minimum` | Version minimale acceptée. Une app plus ancienne est **bloquée** par l'écran « Mise à jour nécessaire ». À réserver aux cas graves. |
| `ios` | Page App Store (`https://apps.apple.com/app/id…`). Facultatif : sinon l'app la trouve seule. |
| `android` | Page Google Play. Facultatif. |

Vide = rien ne se passe.

**Après chaque publication validée par Apple** : mettre `latest` au numéro
publié (celui de `app.json` → `expo.version`), puis commit + push. Pas avant
la validation : les utilisateurs seraient envoyés vers une version qui
n'existe pas encore sur le store.
