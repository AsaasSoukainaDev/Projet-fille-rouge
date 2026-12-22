# Sous-dossier des chapitres (`rapport/chapitres/`)

Ce sous-dossier contient les chapitres modulaires du rapport de la Plateforme de gestion de webinaires.

## 1. Rôle du sous-dossier

- Découper le rapport en sections thématiques faciles à relire.
- Distinguer les hypothèses, les décisions à valider et les éléments déjà réalisés.
- Faciliter la mise à jour des chapitres sans confondre la conception et la réalisation.

## 2. Chapitres inclus

- `1 - Remerciement.md` à `19 - Conclusion.md` : rapport complet, de l'introduction et du cadrage à la conception et au bilan.
- Les profils actuels sont des hypothèses basées sur le cahier des charges; aucune recherche terrain n'est revendiquée.
- Les chapitres de conception décrivent le modèle et les interfaces cibles; ils ne signifient pas que ces fonctions sont codées.

## 3. Règle de nommage et compilation

- Les fichiers sont numérotés de 1 à 19; le tiret remplace les deux-points interdits dans les noms de fichiers Windows.
- Chaque chapitre commence par un titre Markdown de niveau 1.
- `2 - Table des matières.md` contient le sommaire Markdown et le marqueur `<!-- SOMMAIRE -->`.
- Aucun script d'assemblage n'est actuellement présent. Le rapport consolidé `../rapport.md` est maintenu séparément; il faudra le synchroniser après modification des chapitres.
