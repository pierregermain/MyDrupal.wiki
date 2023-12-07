# Themes

https://www.drupal.org/project/project_theme   
https://www.drupal.org/project/project_module

https://www.drupal.org/project/gin
https://www.drupal.org/project/tara

## Subthemes

Barrio (Bootstrap 4/5) (https://www.drupal.org/project/bootstrap_barrio)  
Bootstrap 4 (https://www.drupal.org/project/bootstrap4)  
Bootstrap 5 (https://www.drupal.org/project/bootstrap5)  
Zurb Foundation (https://www.drupal.org/project/zurb_foundation)  

https://www.drupal.org/project/d8w3css



# Administration

https://www.drupal.org/project/admin_toolbar


# Users
https://www.drupal.org/project/masquerade

# Functionality

https://www.drupal.org/project/back_to_top

https://www.drupal.org/project/replicate  
https://www.drupal.org/project/replicate_ui

# Taxonomy

https://www.drupal.org/project/taxonomy_menu  
https://www.drupal.org/project/taxonomy_unique  
https://www.drupal.org/project/taxonomy_manager

# Editors

https://www.drupal.org/project/editor_file  
https://www.drupal.org/project/editor_advanced_link

# Content Types

https://www.drupal.org/project/field_group  
https://www.drupal.org/project/dynamic_entity_reference  
https://www.drupal.org/project/simplify

# Media
https://www.drupal.org/project/image_effects  
https://www.drupal.org/project/colorbox


# SEO

https://www.drupal.org/project/pathauto  
pathauto needs  
https://www.drupal.org/project/token  
https://www.drupal.org/project/ctools


# Search

https://www.drupal.org/project/search404


# Multilang

https://www.drupal.org/project/dropdown_language  

https://www.drupal.org/project/language_access  

# Feeds

https://www.drupal.org/project/aggregator

http://drupal.org/project/google_analytics

# Backups

https://www.drupal.org/project/backup_migrate

# Paragraphs

https://www.drupal.org/project/paragraphs


Para la traducción de paragraphs tenemos que tener en cuenta que debe configurarse a nivel de campo
del tipo de paragraphs, y no en el campo de tipo referencia a paragraph que se añade al tipo
de contenido. Puedes leer más sobre esta excepción en: Multilang: OJO: https://www.drupal.org/node/2735121  

Para mostar referencia a paragraph cómo tabla:
https://www.drupal.org/project/reference_table_formatter

### Paragraphs bootstrap:

https://www.drupal.org/project/bootstrap_paragraphs 
OJO: Necesita https://www.drupal.org/project/viewsreference y https://www.drupal.org/project/bootstrap_library

  505  composer require 'drupal/viewsreference:^2.0@beta'
  506  composer require 'drupal/bootstrap_paragraphs:^2.0@beta'

Luego seguir lo del curso

# Webforms

http://drupal.org/project/webform

To enable uploading files in webform you need to enable in your sites/default/settings.php the privates files directory path: $settings['file_private_path'] = '/private'; where '/private' is your privates files directory path. 













