# Formations en ligne — Pavillon de l'Avenir

Page d'accueil servie à https://mathieuocp.github.io/ (GitHub Pages).
Elle donne accès aux formations : pont roulant, chariot élévateur, camion-grue, chargeur sur roues.

Pour ajouter une formation : ajouter une ligne dans la liste `PROJETS` de `index.html`
(nom du dépôt, titre, texte, image).

Images des cartes : `assets/*.webp`, vues rapprochées tirées du modèle 3D de chaque formation.
Version affichée : lue dans `src/version.js` de chaque formation (mise à jour automatique à chaque publication).

Bouton de version : ouvre les dernières mises à jour (pull requests fusionnées dans `main`, avec leur date ; détails tirés du README de la formation).

Section « Pour aller plus loin » : le rapport de création (`presentation.html`, images dans `assets/presentation/`)
et la visite virtuelle 360° (dépôt `visite360cfppa`), écrits directement dans les pages.
