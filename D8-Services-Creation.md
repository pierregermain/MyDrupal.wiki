# Creación de un servicio personalizado

Pasos:

## 1. Registrar el servicio en el archivo services.yml

```
services:
  mymodule.courses:
    class: Drupal\mymodule_plugins\mymoduleCourses
    arguments: [ "%mymodule.courselist%" ]
parameters:
  mymodule.courselist:
    - { title: 'Experto en Drupal 8 Site Building', tutor: 'Fran Gil', duration: 4, hours: 180 }
    - { title: 'Experto en Drupal 8 Back-End Development', tutor: 'Fran Gil', duration: 6, hours: 300 }
    - { title: 'Experto en Drupal 8 Front-End Development', tutor: 'Fran Gil', duration: 4, hours: 180 }
    - { title: 'Máster en Drupal 8', tutor: 'Fran Gil', duration: 14, hours: 660 }
```

## 2. Crear la Interfaz

/src/mymoduleCoursesInterface.php
```
<?php

namespace Drupal\mymodule_plugins;

interface mymoduleCoursesInterface {

  public function getCourses();

}
```
## 3. Crear la clase de servicio

/src/mymoduleCourses.php



```
<?php

namespace Drupal\mymodule_plugins;

class mymoduleCourses implements mymoduleCoursesInterface {

  protected $courses;

  public function __construct($courses) {
    $this->courses = $courses;
  }

  public function getCourses() {
    return $this->courses;
  }

}
```

# Utilizar el servicio creado

/src/Controller/mymodulePluginsController
```
<?php
/**
 * @file
 * Contains
 * \Drupal\mymodule_plugins\Controller\mymodulePluginsController.
 */

namespace Drupal\mymodule_plugins\Controller;

use Drupal\Core\Controller\ControllerBase;
use Drupal\mymodule_plugins\mymoduleCoursesInterface;
use Symfony\Component\DependencyInjection\ContainerInterface;

class mymodulePluginsController extends ControllerBase {

  protected $mymoduleCourses;

  public function __construct(mymoduleCoursesInterface $mymodule_courses) {
    $this->mymoduleCourses = $mymodule_courses;
  }

  public static function create(ContainerInterface $container) {
    return new static(
      $container->get('mymodule.courses')
    );
  }

  public function courses() {
    $list = $this->mymoduleCourses->getCourses();
    $header = [
      $this->t('Title'),
      $this->t('Tutor'),
      $this->t('Duration (months)'),
      $this->t('Hours'),
    ];
    $build['mymodule_plugins_table'] = [
      '#type' => 'table',
      '#header' => $header,
      '#rows' => $list,
    ];
    return $build;
  }
}
```

