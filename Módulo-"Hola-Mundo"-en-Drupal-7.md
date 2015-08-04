Vamos a crear un  módulo simple que exponga el típico Hello World en el Home.

Pasos a seguir:

1. Crear la carpeta siguiente en nuestra instancia de drupal:
`sites/all/modules/holamundo`

2. Añadir el fichero `holamundo.info`

  ```
  name = Hola Mundo
  description = Contenedor con código tipo Hola Mundo
  package = holamundo
  core = 7.x
  files[] = holamundo.module
  ```

3. Añadir el fichero `holamundo.module`
Vamos a añadir a una liga el típico "Hola Mundo"

  ``` 
  <?php
  /**
  * Holamundo con código tipo Hola Mundo 
  * Es importante que "holamundo" sea el nombre del package
  * Implementa hook_help()
  */
  function holamundo_help($path,$arg) {
    if ($path == 'admin') {
      $output = '<p>' . t('Hola Mundo') . '</p>';
      return $output;
    }
  }
  ```
4. Habilitar el módulo `drush en holamundo`
5. `drush cc all`
5. Ir a la siguiente ruta */admin*
6. Verás el string *Hola Mundo*

#### Referencias:

Este Wiki esta basado en el siguiente:  
https://speakerdeck.com/igasi/training-how-begin-drupal-7-modules-development-introduccion

  