# Introducción

## Sobre los filtros

 - Los filtros se aplican en el momento de generar la presentación del sitio (cargar la página en el navegador).
 - internamente la base de datos almacena el texto original sin aplicarle ningún tipo de transformación.
 - se aplican en cierto orden

## Filtros dsiponibles por defecto

 - Mostrar un texto sin formato
 - Limitar etiquetas HTML
 - Convertir saltos de línea
 - Convertir URL's en enlaces
 - Corregir HTML defectuoso
 - Alinear imágenes con el atributo data-align

## Formatos de texto por defecto en drupal

 - Basic HTML
 - Restricted HTML
 - Full HTML
 - Plain text

# Crear un filtro

## Características de los filtros

 - Son plugins con el Annotation tipo @Filter
 - Extienden a [FilterBase](https://api.drupal.org/api/drupal/core!modules!filter!src!Plugin!FilterBase.php/class/FilterBase/8) que a su vez implemente [FilterInterface](https://api.drupal.org/api/drupal/core!modules!filter!src!Plugin!FilterInterface.php/interface/FilterInterface/8)

## Ejemplo: Crear un filtro que sustituya palabras de una lista con asteriscos

 - Ubicación: /mymodule/src/Plugin/Filter/FilterBlackList.php

 - Dentro del Annotation le decimos a @Filter de que tipo de filtro se trata. Podemos usar varios valores:
   - FilterInterface::TYPE_HTML_RESTRICTOR: Para restringir etiquetas HTML
   - FilterInterface::TYPE_MARKUP_LANGUAGE: Para convertir código HTML desde código txt
   - FilterInterface::TYPE_TRANSFORM_REVERSIBLE
   - FilterInterface::TYPE_TRANSFORM_IRREVERSIBLE










