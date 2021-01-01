# Entidades de contenido

## Creación de Entidades de contenido

Para generar una entidad de contenido lo más fácil es hacerlo con la **drupal console**

```
drupal generate:entity:content
```

Esto nos crea una entidad con su listado que admite operaciones CRUD. La entidad por defecto tiene las siguientes propiedades:

## Ejemplo, creación de Entidad Message

### Interfaz /src/Entity/MessageEntityInterface.php

 - extiende de ContentEntityInterface, EntityChangedInterface y EntityOwnerInterface






---

## Creación de bundles


Para generar un bundle podemos hacerlo asi

```
drupal generate:entity:bundle
```