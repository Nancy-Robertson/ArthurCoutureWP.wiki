* Installer WordPress et piwigo séparément
## Dans Piwigo
* installer et activer le plugin community  (https://piwigo.wordpress.com/tag/user-upload/)
* sélectionner Francais Québec comme langue par defaut
## Dans phpMyAdmin
* Dans la base de données de piwigo, créer un view sur la table des usagers de wordpress  (https://stackoverflow.com/questions/10694601/creating-view-across-different-databases)
```
CREATE VIEW `droica0_piwi655`.`wpac_users_view` AS SELECT * FROM `droica0_wpac`.`wprxac_users`;
```
## Dans WordPress
* Dans wordpress ajouter et activer extension passwords bcrypt, logout/login
* Dans wordpress ajouter un utilisateur invité 
  * son nom importe peu disons: guest_piwigo
  * on utilisera son ID: 56 pour `$conf['guest_id']` de config.inc.php

## Dans FileManager
* Aller aux fichiers installés pour piwigo, ajouter local/config/config.inc.php  pour utiliser la table externe (https://fr.piwigo.org/forum/viewtopic.php?pid=227171)
```
<?php
/* Dans cette fenêtre, configurer votre galerie Piwigo. */

// Pour activer l'identification basée sur WordPress
$conf['external_authentification'] = true;
// Indique la nouvelle table des utilisateurs
$conf['users_table'] = 'wpac_users_view';

// Mapping des champs de Piwigo (1er) vers ceux de WordPress (2ème)
$conf['user_fields'] = array(
      'id' => 'ID',
      'username' => 'user_login',
      'password' => 'user_pass',
      'email' => 'user_email'
      );

// Défini le compte Invité
$conf['guest_id'] = 56;      
// Défini le compte Webmaster
$conf['webmaster_id'] = 1;
// Modèle pour la création d'un compte
$conf['default_user_id'] = 52;

// Nouveaux albums seront prives
$conf['newcat_default_status'] = 'private';

// Default behaviour when a new album is created: should the new album inherit the group/user
// permissions from its parent? Note that config is only used for Ftp synchro,
// and if that option is not explicitly transmit when the album is created.
// Pour que les albums crées avec le Community plugin aient
// les bonnes permission de groupe
// Ref: https://piwigo.org/forum/viewtopic.php?id=24946&fbclid=IwAR0CdDD2UrzvR7mZ8MAWLMydCgsgrgstR_dt83vnbPgJTv9xZVd9NmFvNRI
$conf['inheritance_by_default'] = true;

// TODO https://github.com/Piwigo/Piwigo/issues/937
// Pour que l'on puisse assigner par defaut la permission au groupe Tous 
// de voir les nouveaux albums
?>
```
## Piwigo : Ajouter des photos
* sous menu `Explorer`

## Pour Utiliser WordPress extension Piwigo Media 
  * pwg-image - display a single image: [pwg-image site="http://..." id="IMAGE_ID"]
  * pwg-category - display any number of images from a category: [pwg-category site="http://..." id="CATEGORY_ID" images="NUMBER_OF_IMAGES_TO_DISPLAY" page="PAGE_INDEX"]
  * pwg-gallery - display Piwigo categories as inline galleries: [pwg-gallery site="http://..." id="CATEGORY_ID" images="NUMBER_OF_IMAGES_TO_DISPLAY" page="PAGE_INDEX" height="GALLERY_HEIGHT"]

# TO TRY
* Use piwigo press extension in wordpress and add shortcode with credentials (https://piwigo.org/forum/viewtopic.php?id=21335)
  * cet article utilises piwigoPress 2.22, on est a 2.32
  * Créer un shortcode assez facile
  * WP std auth request: https://stackoverflow.com/questions/33990046/wp-remote-get-not-passing-authentication
* piwigopress source: https://github.com/norbusan/piwigopress