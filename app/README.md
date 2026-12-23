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

# app/occasions.json — dates annoncées (Ramadan, Aïd…)

Lu par l'app au lancement et au retour dans l'app (`src/occasions/` dans
qurapp) : toutes les 30 min, et toutes les 2 min le soir du doute. GitHub peut
garder l'ancien fichier jusqu'à 5 min.

Une ligne par mois annoncé : `"1448-09": "2027-02-08"` veut dire « le 1er
ramadan 1448 est le 8 février 2027 ». Le mois est son numéro :

| 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| mouharram | safar | rabiʿ I | rabiʿ II | joumada I | joumada II | rajab | chaabane | **ramadan** | **chawwal** | dhou al-qiʿda | **dhou al-hijja** |

`MA`, `FR`… : code du pays de la ville choisie dans l'app. `*` : tous les pays
sans ligne à eux, sauf le Maroc.

**Au Maroc, le soir de l'annonce du ministère des Habous** : ajouter la ligne
du mois dans `MA`, puis « Commit changes ». Soirs qui comptent en 2027 :
8 janvier (08), 7 février (09), 8 mars (10), 7 mai (12), 5 juin (`1449-01`),
3 août (`1449-03`).

Sans ligne, l'app garde sa date calculée. Une date à plus de trois jours du
calcul est ignorée (faute de frappe). Un fichier illisible aussi : attention
aux virgules, pas de virgule après la dernière ligne.
