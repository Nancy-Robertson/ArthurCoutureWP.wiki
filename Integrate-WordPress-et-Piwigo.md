* Installer chacune des applications independamment
* Dans la base de données de piwigo, créer un view sur la table des usagers de wordpress  (https://stackoverflow.com/questions/10694601/creating-view-across-different-databases)
* Dans wordpress ajouter et activer extension passwords bcrypt, logout/login
* Dans wordpress ajouter un utilisateur invité
* dans piwigo, ajouter local/config/config.inc.php  pour utiliser la table externe (https://fr.piwigo.org/forum/viewtopic.php?pid=227171)
* WordPress extension Piwigo Media 
  * pwg-image - display a single image: [pwg-image site="http://..." id="IMAGE_ID"]
  * pwg-category - display any number of images from a category: [pwg-category site="http://..." id="CATEGORY_ID" images="NUMBER_OF_IMAGES_TO_DISPLAY" page="PAGE_INDEX"]
  * pwg-gallery - display Piwigo categories as inline galleries: [pwg-gallery site="http://..." id="CATEGORY_ID" images="NUMBER_OF_IMAGES_TO_DISPLAY" page="PAGE_INDEX" height="GALLERY_HEIGHT"]

# TO TRY
* Use piwigo press extension in wordpress and add shortcode with credentials (https://piwigo.org/forum/viewtopic.php?id=21335)
  * cet article utilises piwigoPress 2.22, on est a 2.32
  * Créer un shortcode assez facile
  * WP std auth request: https://stackoverflow.com/questions/33990046/wp-remote-get-not-passing-authentication
* piwigopress source: https://github.com/norbusan/piwigopress