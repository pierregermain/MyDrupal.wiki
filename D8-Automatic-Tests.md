# Introducción

## Tipos de Tests
- Tests unitarios. Realizan comprobaciones a nivel de clases. **PHPUnit**
- Tests funcionales. Realizan comprobaciones de funcionalidad a un nivel más alto, simulando la carga del sitio en el navegador. **Simpletest**

## Enlaces Relacionados

Automated tests:
https://api.drupal.org/api/drupal/core!core.api.php/group/testing/8.2.x

PHPUnit in Drupal 8:
https://www.drupal.org/docs/8/phpunit

# Ejecución de tests

## Módulo **Testing**

 - Permite ejecutar los tests desde la consola y UI.
 - Se necesita tener [dependencias](https://www.drupal.org/docs/automated-testing/phpunit-in-drupal/running-phpunit-tests) instaladas.

Pasos:

 - Si ya tienes un proyecto montado sin estas dependencias:
    - borra /vendor
    - borra el .lock file
    - `composer require --dev 'drupal/core-dev:^8.9'`
 - Activar el módulo

## Listado de módulos

 - Ruta: /admin/config/development/testing
 - Desde el listado podemos ejecutar tests tipo Simpletest y PHPUnit









