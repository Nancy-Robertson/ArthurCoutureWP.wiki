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
