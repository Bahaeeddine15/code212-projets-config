# Configuration de recette · Code 212 Projets

Argo CD applique le dossier `recette/` de la branche `main`. Jenkins propose chaque changement
d'image sur une branche `promotion/...`, puis l'intègre après vérification et approbation.

Retour à la version précédente : `git revert --no-edit HEAD`, puis `git push`.
