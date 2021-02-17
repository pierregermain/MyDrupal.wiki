Páginas relacionadas:
 - [Formularios - Creación](https://github.com/pierregermain/MyDrupal/wiki/D8-Formularios---Creaci%C3%B3n)
 - [Formularios - Elementos](https://github.com/pierregermain/MyDrupal/wiki/D8-Formularios---Elementos)
 - [Formularios - Avanzado](https://github.com/pierregermain/MyDrupal/wiki/D8-Formularios-Avanzado)
 - [**Formularios - jQuery y Ajax**](https://github.com/pierregermain/MyDrupal/wiki/D8-Formularios---jQuery-y-Ajax)

Índice:

- [Introducción a JavaScript en Drupal](#introducción-a-javascript-en-drupal)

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

# Añadir librería jQuery a nuestro módulo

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

### Desde los temas

```
name: Bartik
type: theme
base theme: classy
description: 'A flexible, ...'
package: Core
libraries:
  - bartik/global-styling
```








- [Introducción a jQuery](#introducción-a-jquery)
- [Librerías jQuery en el núcleo](#librerías-jquery-en-el-núcleo)
- [Carga condicional de elementos de formulario (#states)](#carga-condicional-de-elementos-de-formulario-states)
- [Ajax en Drupal](#ajax-en-drupal)
- [Ajax en formularios](#ajax-en-formularios)
- [Autocompletado de elementos](#autocompletado-de-elementos)


# Introducción a JavaScript en Drupal
# Introducción a jQuery
# Librerías jQuery en el núcleo
# Carga condicional de elementos de formulario (#states)
# Ajax en Drupal
# Ajax en formularios
# Autocompletado de elementos