# Correspondance des dossiers d'images (noms fixes)

Chaque projet utilise maintenant un **nom de dossier fixe** (`data-folder="..."`).
Les numéros affichés sur la page (`01`, `02`, `03`, ...) se **calculent automatiquement** selon l'ordre des blocs `<article>` dans `index.html`.

Pour changer l'ordre d'un projet, déplace simplement son bloc `<article>` plus haut ou plus bas dans `index.html` — aucune image ne sera jamais mélangée !

| Ordre actuel | Section | Projet | Dossier fixe (`data-folder`) | Fichiers présents |
|---|---|---|---|---|
| `01` | Conception | Chariot élévateur avec cric | `images/chariot/` | `1.jpg`, `2.jpg`, `3.jpg`, `4.jpg`, `5.jpg`, `6.jpg` |
| `02` | Conception | Électronique du robot dragon | `images/pcb-dragon/` | `1.jpg` |
| `03` | Conception | Boîtiers pour PCB (impression 3D et composites) | `images/boitiers-pcb/` | *(vide — image manquante)* |
| `04` | Conception | Couvercles d'impound batterie (ASC 2026) | `images/impound/` | *(vide — image manquante)* |
| `05` | Conception | Boîtier de manette | `images/manette/` | `1.jpg`, `2.jpg`, `3.jpg` |
| `06` | Conception | Accessoires esthétiques pour robot dragon | `images/dragon-cao/` | `1.jpg` |
| *(masqué)* | Conception | Batterie Esteban 13 (`data-hidden="true"`) | `images/batterie/` | *(vide — masqué)* |
| `07` | Fabrication en atelier | Gabarit d'habitacle en PVC (*PVC Pat*) | `images/pvc-pat/` | `1.jpg`, `2.jpg` |
| `08` | Fabrication en atelier | Chevalet d'atelier en bois de récupération | `images/chevalet/` | *(vide — image manquante)* |
