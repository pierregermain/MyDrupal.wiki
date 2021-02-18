Páginas relacionadas:
 - [Formularios - Creación](https://github.com/pierregermain/MyDrupal/wiki/D8-Formularios---Creaci%C3%B3n)
 - [Formularios - Elementos](https://github.com/pierregermain/MyDrupal/wiki/D8-Formularios---Elementos)
 - [Formularios - Avanzado](https://github.com/pierregermain/MyDrupal/wiki/D8-Formularios-Avanzado)
 - [**Formularios - jQuery y Ajax**](https://github.com/pierregermain/MyDrupal/wiki/D8-Formularios---jQuery-y-Ajax)

Índice:

- [Introducción a JavaScript en Drupal](#introducción-a-javascript-en-drupal)
- [Introducción a jQuery](#introducción-a-jquery)
- [Librerías jQuery en el núcleo](#librerías-jquery-en-el-núcleo)
- [Carga condicional de elementos de formulario (#states)](#carga-condicional-de-elementos-de-formulario-states)
- [Ajax en Drupal](#ajax-en-drupal)
- [Ajax en formularios](#ajax-en-formularios)
- [Autocompletado de elementos](#autocompletado-de-elementos)


# Introducción a JavaScript en Drupal


```
(function () {
  'use strict';
  // Custom javascript
})();
```

En Drupal:
 - todo código JavaScript debe declararse dentro de una función de cierre (closure)
 - siempre debe utilizarse la directiva 'use strict'
 - Pasando el parámetro $ a esta función podremos usar internamente la función $(), alias de jQuery()

```
(function ($) {
  'use strict';
  //jQuery code
})(jQuery);
```

## Añadir librería jQuery a nuestro módulo

1. Creamos nuestro fichero de librerías: mymodule.libraries.yml

En este ejemplo:
 - estamos definiendo una librería js y otra de css
 - le ponemos dependencia hacia jQuery

```
foo:
  version: 1.x
  css:
    theme:
      css/foo.css: {}
  js:
    js/foo.js: {}
  dependencies:
    - core/jquery
```


2. Creamos nuestro fichero js en la ruta especificada en la librería


```
(function ($) {
    'use strict';
    $(document).ready(function() {
        $(".fadeout").delay(2000).fadeOut(3000);
    });
})(jQuery)
```

## Otras formas de añadir librearía js

### Añadir liberías desde los themes

```
name: Bartik
type: theme
base theme: classy
description: 'A flexible, ...'
package: Core
libraries:
  - bartik/global-styling
```

### Añadir librerías desde el render array

```
$build['foo'] = [
  '#markup' => $this->t('Lorem ipsum...'),
  '#attached' => [
  'library' => [
    'forcontu_jquery/forcontu_jquery.bar',
    ],
  ],
];
```

### Añadir librería desde un twig

Se hace con `attach_library()('mymodule/mylibrary')`

```
{% block messages %}
  {% if message_list is not empty %}
    {{ attach_library('bartik/messages') }}
    <div class="messages__wrapper layout-container">
      {{ parent() }}
    </div>
  {% endif %}
{% endblock messages %}
```

### Añadir libraría desde un preprocess

```
/**
* Implements hook_preprocess_HOOK() for maintenance_page.
*/
function seven_preprocess_maintenance_page(&$variables) {
  $variables['#attached']['library'][] = 'seven/maintenance-page';
}
```
### Añadir librearía a ciertas páginas

```
/**
* Implements hook_preprocess_HOOK() for page.
*/
function forcontu_theming_preprocess_page(&$variables) {
  $variables['page']['#cache']['contexts'][] = 'route';
  if (\Drupal::routeMatch()->getRouteName() === 'forcontu_theming.render_elements') {
    $variables['#attached']['library'][] = 'forcontu_theming/forcontu_theming.css';
  }
}
```

```
/**
* Implements hook_page_attachments().
*/
function foo_page_attachments(array &$attachments) {
  $attachments['#attached']['library'][] = 'foo/bar';
  if (!\Drupal::currentUser()->hasPermission('custom permissions')) {
    $attachments['#attached']['library'][] = 'foo/baz';
  }
}
```

Más info: https://www.drupal.org/docs/8/creating-custom-modules/adding-stylesheets-css-and-javascript-js-to-a-drupal-8-module






# Introducción a jQuery
# Librerías jQuery en el núcleo
# Carga condicional de elementos de formulario (#states)
# Ajax en Drupal
# Ajax en formularios
# Autocompletado de elementos