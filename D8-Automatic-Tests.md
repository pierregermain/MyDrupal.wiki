- [Introducción](#introducción)
	- [Tipos de Tests](#tipos-de-tests)
	- [Enlaces Relacionados](#enlaces-relacionados)
- [Ejecución de tests](#ejecución-de-tests)
	- [Módulo **Testing**](#módulo-testing)
	- [Ejecución de tests](#ejecución-de-tests-1)
		- [Desde la UI](#desde-la-ui)
		- [Desde la consola](#desde-la-consola)
		    - [Listado](#listado)
		    - [Ejecución](#ejecución)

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

## Ejecución de tests

### Desde la UI

 - Listado de test:
    - Ruta UI: `/admin/config/development/testing`
 - Desde el listado podemos ejecutar 
    - tests tipo Simpletest 
    - tests tipo  PHPUnit
 - Nota: xdebug debe estar desactivado

### Desde la consola

#### Listado
```
cd web
php core/scripts/run-tests.sh --list
```

#### Ejecución
```
cd web
php core/scripts/run-tests.sh --class 'Drupal\Tests\block\Kernel\BlockStorageUnitTest'
```

Esto nos devuelve:
```
Drupal test run
---------------

Tests to be run:
  - Drupal\Tests\block\Kernel\BlockStorageUnitTest

Test run started:
  Monday, March 1, 2021 - 10:47

Test summary
------------

Drupal\Tests\block\Kernel\BlockStorageUnitTest                 2 passes                                      

Test run duration: 3 sec
```

# Test Unitarios

# Test Funcionales (Simpletest)

# Test Funcionales (PHPUnit)












