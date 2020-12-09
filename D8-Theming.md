Conviene al trabajar en local con themes
 - Habilitar "Reconstruir el registro de temas con cada carga de página".
 - desactivar la opción "Combinar archivos CSS".

# Estructura de un Theme
 - *.info.yml. Es obligatorio. [Valores posibles](https://www.drupal.org/docs/8/theming-drupal-8/defining-a-theme-with-an-infoyml-file)
    - Contiene las regiones del tema. Se deberían usar los mismos nombres que las que se usan en bartik por compatibilidad
 - *.libraries.yml. Archivos css/js que usa el theme
 - *.breakpoints.yml. Definición  de los breakpoints (diseño responsivo) del tema
 - *.theme. Preprocceses
 - *.logo.png
 - *.screenshot.png
 - css/
 - js/
 - templates
    - Las regiones se usan en page.html.twig con el formato page.nombre_region
 - config/

# Creación de un subtema a partir de Bartik

*.info.yml
```
name: 'Bartik Forcontu'
type: theme
base theme: bartik
description: 'Subtema a partir de Bartik'
core: '8.x'
libraries:
  - b_forcontu/global-styling
```
*.libraries.yml
```
global-styling:
  css:
    theme:
      css/style.css: {}
```
css/style.css
```
#header {
  background-color: #C7D0D6;
  background-image: none;
}
```

