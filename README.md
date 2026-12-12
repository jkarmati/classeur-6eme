# Les cours de M. Karmati · Collège Marie-Laurencin

Site des élèves : **https://jkarmati.github.io/**

| Adresse | Contenu |
|---|---|
| `/` | Accueil : choix du niveau |
| `/6e/` `/5e/` `/3e/` | Page du niveau : classeur, classe WIMS, parcours libre |
| `/<niveau>/classeur/` | Classeur virtuel (fiches + six intercalaires) |
| `/<niveau>/classeur/gestion.html` | Espace enseignant du classeur (dépôt et ordre des documents) |
| `/<niveau>/parcours/` | Parcours WIMS libre, sans compte (modules publics AMU dans `modules/`) |
| `/<niveau>/capsules/` | Capsules vidéo (méthode + exercice corrigé) ; vidéos dans `capsules/videos/<code>.mp4`, liste dans `capsules.json` |
| `/6e/revisions/` | Révisions du DS de 6e |
| `/classeur-6eme/…` | Redirections des anciennes adresses |

- Les documents de chaque classeur sont dans `<niveau>/classeur/documents/`, l'ordre dans `<niveau>/classeur/ordre.json`.
- Les liens de connexion aux classes WIMS AMU (6e4, 5e, 3e3) et les textes des pages de niveau sont générés dans `index.html`, `6e/index.html`, `5e/index.html`, `3e/index.html` ; le style commun est `assets/site.css`.
- Le jeton GitHub de l'espace enseignant doit avoir « Contents : Read and write » sur le dépôt **jkarmati.github.io**.

Voir **GUIDE_INSTALLATION.md** pour l'espace enseignant.
