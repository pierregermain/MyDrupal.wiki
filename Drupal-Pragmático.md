# Trabajo con Taxonomías

### Obtener Nombre
```
/**
 * Get the taxonomy name
 */
function bs_get_taxonomy_name($tid){
    $term = taxonomy_term_load($tid);
    $name = $term->name;
    return array('taxonomy_name' => $name);
}
```

### Uso de UUID's

desde `/sites/default/config`

```
$conf['vid_machine_name']['tax1'] = '5d9f1331-f4d3-40c3-9a22-f47711a69a8b';
$conf['vid_machine_name']['tax2'] = '6d09fcc7-7455-48ad-a186-58b28fd04e16';
```

desde `hook_init`

```
/**
 * Implements hook_init()
 */
function mrt_photodashboard_init(){
  $vocubulary = variable_get('vid_machine_name', array());

  if ($type_vocabulary = taxonomy_vocabulary_machine_name_load('vocabulary_machine_name')) {
    
    /* Revisar 
    * @param $max_depth
    *   The number of levels of the tree to return. Leave NULL to return all levels.
    * @param $load_entities
    *   If TRUE, a full entity load will occur on the term objects. Otherwise they
    *   are partial objects queried directly from the {taxonomy_term_data} table to
    *   save execution time and memory consumption when listing large numbers of
    *   terms. Defaults to FALSE.*/
    
    if ($terms = taxonomy_get_tree($type_vocabulary->vid, 0, NULL, TRUE)) {
      foreach ($terms as $term) {
        switch ($term->uuid) {
          case $vocubulary['term_name1']:
            define ('MACHINE_NAME_VOCABULARY__TERM_NAME1__TID', $term->tid);
            define ('MACHINE_NAME_VOCABULARY__TERM_NAME1__NAME', $term->name);
            break;
          case $vocubulary['term_name2']:
            define ('MACHINE_NAME_VOCABULARY__TERM_NAME2__TID', $term->tid);
            define ('MACHINE_NAME_VOCABULARY__TERM_NAME2__NAME', $term->name);
            break;
        }
      }
    }
  }
}
```

# Otras Funciones interesantes

### Mail
```
/**
 * Get the User Email
 */
function bs_get_user_mail($uid){
    $user=user_load($uid);
    return array('user_email' => $user->mail);
}
```


