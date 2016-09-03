# Installation de l'application
## Côté serveur
### Composants 
* PHP 5.6.19
* MySQL 5.7.11
* Apache 2.4.18

### Fichiers
Utiliser le fichier api.php dans le dossier server du projet et le placer dans un dossier gj_evaluations situé dans le root du serveur web.

Apache >> www >> gj_evaluations >> api.php | qui est accessible par http://localhost/gj_evaluations/api.php **(URL_API)**

### Base de données
* Ajouter une base gj_evaluation
* Ajouter les tables à l'aide des scripts sql

Attention à l'encodage : utiliser utf8_general_gi

## Côté client
### Composants
* AngularJS 1.5.X
* Underscore

### Fichiers
index.html + styles (css) + scripts (js)
l'url de l'API web services est paramétrée dans index.constants.js