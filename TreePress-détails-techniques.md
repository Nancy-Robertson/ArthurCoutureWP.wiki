* Les membres de l'arbre sont représentés par un WP custom post type: member [Ref on WP custom post types](https://kinsta.com/blog/wordpress-custom-post-types/)
* La date de naissance dans la table postmeta

## Liste des anniversaires de naissance
```
SELECT post_id, post_title, meta_value 
FROM `wprxac_postmeta`,`wprxac_posts` 
WHERE `meta_key` = 'born' AND wprxac_posts.id = wprxac_postmeta.post_id
```

### Treepress meta_key list observed on 2021-08-12:
* born
* spouse
* gender
* mother
* father
* more_fact_value
* more_fact_label
* chart
* died
* address

# Displaying results
* Tutorial at: https://www.youtube.com/watch?v=1LwWa0li09c
  * Plugin: Insert PHP Code Snippet
  * `global $wpdb;`
  * `$result = $wpdb->get_results( "SELECT ...");`
  * `foreach ($result as $row) {`
    * `echo "<tr><td>" . $row->col1 . "</td><td>" . $row->col2 . "</td><td>" . $row->col3 . "</tr>";`
  * `}`
  * Remplacé plugin par: Shortcodes Blocks Creator Ultimate qui permets de passer des paramètres

## Anniversaires de Naissances
```
SELECT * FROM ( 
( 
    SELECT LPAD(DAY(meta_value), 2, '0') AS jour, post_title AS name, meta_value AS date, MONTH(meta_value) AS mois, 'arbre' as origin 
    FROM wprxac_postmeta, wprxac_posts 
    WHERE meta_key = 'born' AND wprxac_posts.id = wprxac_postmeta.post_id ) 
UNION 
( 
    SELECT LPAD(DAY(DATE), 2, '0') AS jour, name, date, MONTH(date) AS mois, 'widget' AS origin 
    FROM wprxac_birthdays t1 LEFT JOIN wprxac_posts t2 ON t2.post_title = t1.name 
    WHERE t2.post_title IS NULL ) 
) AS t WHERE mois = $atts[mois]
ORDER by jour
```

## Anniversaires de Décès
```
SELECT post_id, post_title, meta_value, LPAD(DAY(meta_value),2,'0') as jour 
FROM wprxac_postmeta,wprxac_posts 
WHERE meta_key = 'died' AND wprxac_posts.id = wprxac_postmeta.post_id AND month(meta_value) = " . $atts[mois] . " 
ORDER by jour
```
# Gallery add-on
![image](https://user-images.githubusercontent.com/29583050/129374732-f97e6555-a604-4440-bc0a-3cec36c1ef6e.png)
![image](https://user-images.githubusercontent.com/29583050/129374822-17d50341-56db-4612-b3e1-bd597be55179.png)
![image](https://user-images.githubusercontent.com/29583050/129375222-f21dae69-0a21-4918-b635-b4ef86e7574a.png)

# Integration avec Birthday widget
## Le code de birthday widget est ici: https://github.com/wp-plugins/birthdays-widget
## Ajout dans fichier: birthdays-widget-ajax-callback.php
```
function birthdays_widget_check_for_birthdays( $all = false, $admin_table = false ) {
[...]
    $results = birthdays_widget_check_for_birthdays_treepress($results, $all, $admin_table);

    return $results;
}
```
```
function birthdays_widget_check_for_birthdays_treepress($results, $all, $admin_table) {
    global $wpdb, $plugin_errors;

    $table_name = $wpdb->prefix . "postmeta";
    $table2_name = $wpdb->prefix . "posts";
	$field_date_name = "meta_value";
	$fields = "post_id, post_title as name, $field_date_name as date, LPAD(DAY(meta_value),2,'0') as jour";
	$condition = "meta_key = 'born' AND id = post_id";
    if ( $all ) {
        $query = "SELECT * FROM $table_name ORDER BY DATE_FORMAT(date, '%m-%d');";
		$query = "SELECT $fields FROM $table_name, $table2_name WHERE $condition ORDER BY DATE_FORMAT($field_date_name, '%m-%d');";
        $results_treepress = $wpdb->get_results( $query );
    } else {
        $query = "SELECT $fields FROM $table_name, $table2_name WHERE $condition AND $field_date_name LIKE '%%%s' ;";
        $results_treepress = $wpdb->get_results( $wpdb->prepare( $query, date_i18n( '-m-d' ) ) );
    }
    nancy_write_log("birthdays_widget_check_for_birthdays_treepress");
    nancy_write_log("Query: $query");
    nancy_write_log("First Result: ");
    nancy_write_log($results_treepress[0]);


    foreach ( $results_treepress as $key => $row ) {
        $tmp_user = new stdClass();
		$tmp_user->name = $row->name;
		$tmp_user->date = $row->date;
		if (!$admin_table) { 
		    // admin_table displays lists of birthdays
		    // in admin interface
		    // Otherwise, for widget use, convert date to integer timestamp
		    $tmp_date = date_create_from_format( 'Y-m-d', $row->date );
		    if ($tmp_date) {
		        $tmp_user->date = $tmp_date->getTimestamp() ;
		    } else {
		        $tmp_user->date = 0;
		    }
		}
		$tmp_user->url = get_permalink( $row->post_id );
        $tmp_user->image = get_the_post_thumbnail_url ($row->post_id );
        $tmp_user->email = '';
        $tmp_user->id = ''; // $row->post_id;
        if (strpos($row->name, 'Annette') !== false) nancy_write_log($tmp_user);
		array_push( $results, $tmp_user );
	}

    return $results;
}
```
```
if (!function_exists('nancy_write_log')) {

    function nancy_write_log($log) {
        if (true === WP_DEBUG) {
            if (is_array($log) || is_object($log)) {
                error_log(print_r($log, true));
            } else {
                error_log($log);
            }
        }
    }

}
```
## TODO : Créer une option dans Birthday widget pour desactiver l'intégration TreePress et soumettre un Pull Request

# Force Login Bypass
https://www.linkedin.com/pulse/new-features-force-login-50-kevin-vess
Voir wp-includes/functions.php function my_forcelogin_bypass

# Membre et groupes familiaux
```
Couture = 2
Marmet = 5
Robertson = 6

Table _term_relationships
object_id = post_id
term_taxonomy_id = groupe
```
* choisir les anniversaires d'un groupe en particlier 
```
SELECT post_id, post_title, meta_value, LPAD(DAY(meta_value),2,'0') as jour 
FROM wprxac_postmeta,wprxac_posts, wprxac_term_relationships 
WHERE meta_key = 'born' 
	AND wprxac_posts.id = wprxac_postmeta.post_id 
    AND object_id = post_id
    AND month(meta_value) = "12" 
    AND term_taxonomy_id = "2"
ORDER by jour
```
## TODO
* Quand tous les groupes, ajouter les groupes entre parenthèses

# Shortcodes
## aniversairesdeces
```
<!-- Available PHP variables: -->
<!-- $content:			content of the shortcode (if configured so) -->
<!-- $atts:				array of attributes of the shortcode (if any) -->
<!-- $resources_url:	url of the shortcode resources dir -->

<?php

global $wpdb;
if (!isset($atts['meta_key'])) $atts['meta_key'] = 'died';
if (!isset($atts['family'])) $atts['family'] = '2';
$result = $wpdb->get_results( "SELECT post_id, post_title, meta_value, LPAD(DAY(meta_value),2,'0') as jour FROM wprxac_postmeta,wprxac_posts, wprxac_term_relationships  WHERE meta_key = '" . $atts['meta_key'] . "' AND wprxac_posts.id = wprxac_postmeta.post_id AND object_id = post_id AND month(meta_value) = " . $atts['mois'] . " AND term_taxonomy_id = " . $atts['family'] . " ORDER by jour");


echo "<body>";

// echo "$atts[mois]";
if ($result) {
	switch ( $atts['meta_key']) {
		case 'died' : 
			echo "<h3>Décès</h3>";
			break;
		case 'marriage' :
			echo "<h3>Mariage</h3>";
			break;
	}
		
}
echo "<div><table>";
foreach ($result as $row) {
	echo "<tr><td>" . $row->jour . '</td><td><a href="' .  get_permalink( $row->post_id ). '">' . $row->post_title . "</a></td>";
//        echo "<td>" . $row->meta_value ;
        echo "</tr>";
}
echo "</table></div>";

?>
```
## anniversaireswidget
```
<!-- Available PHP variables: -->
<!-- $content:			content of the shortcode (if configured so) -->
<!-- $atts:				array of attributes of the shortcode (if any) -->
<!-- $resources_url:	url of the shortcode resources dir -->

<?php

global $wpdb;
if (!isset($atts['family'])) $atts['family'] = '2';
$result = $wpdb->get_results( "SELECT * FROM ( ( SELECT LPAD(DAY(meta_value), 2, '0') AS jour, post_title AS name, meta_value AS date, MONTH(meta_value) AS mois, 'arbre' as origin, post_id, term_taxonomy_id as family FROM wprxac_postmeta, wprxac_posts, wprxac_term_relationships  WHERE meta_key = 'born' AND wprxac_posts.id = wprxac_postmeta.post_id AND object_id = post_id ) UNION ( SELECT LPAD(DAY(DATE), 2, '0') AS jour, name, date, MONTH(date) AS mois, 'widget' AS origin, '' as post_id, '2' as family FROM wprxac_birthdays t1 LEFT JOIN wprxac_posts t2 ON t2.post_title = t1.name WHERE t2.post_title IS NULL ) ) AS t WHERE mois = " . $atts['mois'] . " AND family = " . $atts['family'] . " ORDER by jour");


echo "<body>";

// echo "$atts[mois]";
echo "<h3>Naissance</h3>";
echo "<div><table>";
foreach ($result as $row) {
	echo "<tr><td>" . $row->jour . "</td><td>" ;
	if ($row->post_id != '') echo '<a href="' . get_permalink($row->post_id) . '">';
	echo $row->name ;
	if ($row->post_id != '') echo '</a>';
	echo "</td>";
//        echo "<td>" . $row->date ;
        echo "</tr>";
}
echo "</table></div>";

?>
```