# Entidades de contenido

## Creación de Entidades de contenido

Para generar una entidad de contenido lo más fácil es hacerlo con la **drupal console**

```
drupal generate:entity:content
```

Esto nos crea una entidad con su listado que admite operaciones CRUD. La entidad por defecto tiene las siguientes propiedades:

## Ejemplo

Cómo ejemplo vamos a crear una Entidad llamada Message

Ficheros que hay que implementar:

1. Interfaz

 - Fichero: /src/Entity/MessageEntityInterface.php
 - Características:
    - Extiende de ContentEntityInterface, EntityChangedInterface y EntityOwnerInterface
    - Por defecto drupal console nos deja el get y set de los campos name y created date
    - Tenemos que  añadir nuestros getters y setters aqui de los campos que vayamos a crear

2. Entidad Message
 - Fichero: src/Entity/MessageEntity.php
 - Extiende ContentEntityBase
 - Implementa nuestra interfaz creada
 - Contiene Annotations con la siguiente información
    - base_table: Tabla donde se guardan las entidades creadas
 - Cambios a ser realizadas:
    - Cambiar `'label' = 'name'.` por `'label' = 'subject'`
 - OJO: Los fields se añaden en el método baseFieldDefinitions()







---

## Creación de bundles


Para generar un bundle podemos hacerlo asi

```
drupal generate:entity:bundle
```