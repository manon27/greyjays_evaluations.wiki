# Wiki de l'application d'évaluation (club des grey jays)

## Introduction
L'application est à destination des coachs de baseball qui souhaitent évaluer la performance de leurs joueurs, et à destination des joueuses et joueurs qui souhaitent connaître leurs axes d'amélioration.
Le joueur (ou la joueuse) réalise une action sur une position et la mesure de sa performance est enregistrée.

## Description des entités
### Joueur
Caractérisé par son nom, prénom, âge, taille et poids, c'est la personne qui va faire l'objet de l'évaluation.
### Position
Elle permet de situer l'action qui va être évaluée sur le terrain de baseball
### Action
Caractérisée par son libellé, une description et une position, l'action définit le geste (attraper, lancer), la course, ...
### Résultat
Le résultat est l'évaluation du joueur sur une action réalisée sur une position. Une distinction est réalisée entre les résultats enregistrés en match et ceux enregistrés en entraînement. Un horodatage du résultat est à enregistrer, car il peut y avoir plusieurs résultats pour le même joueur, sur la même action et la même position sur le même match : il faut donc une date d'enregistrement précise du résultat.

