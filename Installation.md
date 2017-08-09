# Installation de l'application
## Côté serveur
### Composants 
* PHP 5.6.19
* MySQL 5.7.11
* Apache 2.4.18

### Configuration Apache
Activer le module headers_module (httpd.conf)
Modifier dans le fichier de configuration du virtual host (httpd-vhosts.conf)
* la configuration du document root
DocumentRoot C:/pathtofolder_greyjays_evaluations
* l'autorisation des CORS
	Header always set Access-Control-Allow-Origin "*"
	Header always set Access-Control-Allow-Methods "POST, PUT, GET, DELETE, OPTIONS"
	Header always set Access-Control-Allow-Headers "Content-Type"
Redémarrer Apache
Placer les credentials dans server/conf.php
Adapater la variable RESOURCE_URL dans src/app/index.constant.js (http://localhost/server/index.php/)

### Base de données
* Ajouter une base gj_evaluation
* Ajouter les tables à l'aide des scripts sql
* Ajouter un utilisateur pour le compte admin

Attention à l'encodage : utiliser utf8_general_gi

## Côté client
### Composants
* AngularJS 1.5.X
* Underscore

### Fichiers
index.html + styles (css) + scripts (js)
l'url de l'API web services est paramétrée dans index.constants.js