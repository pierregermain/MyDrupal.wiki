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