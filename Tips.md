## Moving modules

Example: replace `/sites/all/modules` with `/sites/all/modules/contrib`

1. Move the folders from your OS.

2. From the DB udate the following tables:

  ```
  UPDATE system SET filename = REPLACE(filename, 'sites/all/modules', 'sites/all/modules/contrib');
  UPDATE registry SET filename = REPLACE(filename, 'sites/all/modules', 'sites/all/modules/contrib');
  UPDATE registry_file SET filename = REPLACE(filename, 'sites/all/modules', 'sites/all/modules/contrib');
  
  TRUNCATE TABLE cache
  TRUNCATE TABLE cache_bootstrap
  TRUNCATE TABLE cache_menu
  TRUNCATE TABLE cache_page
  TRUNCATE TABLE cache_path
  ```

3. drush cc all


## Logging with drush

`drush_log('Log an event using drush', 'warning');`  
`drush_set_error('Set an error with drush.');`  
`dt('Translate strings with drush');`  
`drush_print('Print to command line with drush');`  
`drush_print_table($rows, TRUE);` //print a command line table with drush  
`drush_confirm('Are you sure you want to continue?', $indent = 0);` //Add drush confirmation  

## Removing nodes from taxonomy pages

```
function XXXX_preprocess_page(&$vars, $hook) {

(...)

    //Only for Sections
    if (!empty($vars['page']['content']['system_main']['term_heading'])) {
            if ($vars['page']['content']['system_main']['term_heading']['term']['#bundle'] == 'section'){
              unset($vars['page']['content']['system_main']['nodes']);
            }
    }

(...)

}
```
