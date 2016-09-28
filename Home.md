# Application d'évaluation (club des grey jays)

## Introduction
L'application est à destination des coachs de Baseball qui souhaitent évaluer la performance de leurs joueur(se)s, et à destination des joueur(se)s qui souhaitent connaître leurs axes d'amélioration.
Le joueur(se) réalise une action sur une position et la mesure de sa performance est enregistrée.

## Description des entités
### Données communes
* identifiant unique
* date de création
* date de modification

### Joueur
C'est la personne qui va faire l'objet de l'évaluation.
* nom (obligatoire)
* prénom (obligatoire)
* e-mail (obligatoire)
* date de naissance (obligatoire)
* date d'inscription (obligatoire)
* taille
* poids

Le triplet (nom, prénom, date de naissance) doit être unique.

### Position
Elle permet de situer l'action qui va être évaluée sur le terrain de Baseball.
* libellé (unique, obligatoire)
* description (obligatoire)

### Action
L'action définit le geste (attraper, lancer), la course à réaliser sur le terrain. Celle-ci est réalisée sur une position.
* libellé (unique, obligatoire)
* description (obligatoire)
* référence de la position (obligatoire)

### Performance
La performance définit le niveau atteint pour une action.
* référence de l'action (obligatoire)
* note (obligatoire)
* valeur mini (obligatoire)
* valeur maxi (obligatoire)

### Résultat
Le résultat est l'évaluation de la performance du joueur(se) sur une position. Une distinction est réalisée entre les résultats enregistrés en match et ceux enregistrés en entraînement. Un horodatage du résultat est à enregistrer, car il peut y avoir plusieurs résultats pour le même joueur(se), sur la même action et la même position sur le même match : il faut donc une date d'enregistrement précise du résultat.
* référence du joueur(se) (obligatoire)
* référence de l'action (obligatoire)
* date de la réalisation (obligatoire)
* en entraînement ou en match (obligatoire)
* valeur de la performance (obligatoire)

## Description des fonctionnalités

### Pour le coach

### Pour le joueur(se)

### Pour l'évaluateur