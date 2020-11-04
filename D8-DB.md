# Conectarse a la DB

3 maneras de hacerlo:
```
$connection = Database::getConnection();
$connection = \Drupal::database();
$connection = \Drupal::service('database');
```

[Schema API](https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Database!database.api.php/group/schemaapi/8): Usamos los ficheros schema para definir cómo guardar nuestros datos en DB

Desde hook_schema() cremos nuestras tablas. Se declara en los ficheros *.install
 
Primero se ejecuta hook_schema y despues hook_install al instalar un módulo.


# Search through a whole database in Drupal? 
(thanks to @juampynr)
```
drush sql-dump --ordered-dump > dump.sql
egrep -rn 'some regex' dump.sql | cut -c1-100
```