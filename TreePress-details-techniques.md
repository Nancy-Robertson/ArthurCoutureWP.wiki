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


