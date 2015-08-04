Vamos a crear un  módulo simple que exponga el típico Hello World en el Home.

Pasos a seguir:

1. Crear la carpeta siguiente en nuestra instancia de drupal:
`sites/all/modules/holamundo`

2. Añadir el fichero `helloworld.info`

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
  */
  function example_help($path,$arg) {
    if ($path == 'admin/help#example') {
      $output = '<h3>' . t('Hola Mundo') . '</h3>';
      return $output;
    }
  }
  ```
4. Habilar el módulo
5. Ir a la siguiente ruta */admin/help/example*