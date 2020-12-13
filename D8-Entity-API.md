# Introducción

## Tipos de Entidades

 - Configuration Entity: 
    - No tienen campos
    - Usan el sistema de configuración para almacenar los datos (similar a configuracion API)
 - Content Entity

[Diagrama](https://www.drupal.org/files/classDrupal_Entities.png)

## Tipo Entidad (Entity Type)

 - Directorio: /src/Entity
 - Annotation: @EntityType

## Bundles

Ejemplo: bundle *article* de entity *Node*

# Operaciones CRUD sobre Entity API

## Comprobación del Objeto Entity

```
// Comprueba si es una entidad
if ($entity instanceof \Drupal\Core\Entity\EntityInterface) {
}

// Comprueba si es una entidad de contenido
if ($entity instanceof \Drupal\Core\Entity\ContentEntityInterface)
{
}

// Comprueba si es una entidad de configuración
if ($entity instanceof
\Drupal\Core\Config\Entity\ConfigEntityInterface) {
}

// Comprueba si es una entidad de tipo Node
if ($entity instanceof \Drupal\node\NodeInterface) {
}
```

```
// Obtiene el tipo de entidad
$entity->getEntityTypeId();
```

## Obtener Información

```
// Obtiene el ID de la entidad
$entity->id();
// Otiene el UUID (identificador único) de la entidad
$entity->uuid();
// Obtiene el bundle (subtipo) de la entidad
$entity->bundle();
// Comprueba si la entidad es nueva (se está creando)
$entity->isNew();
// Obtiene la etiqueta de la entidad.
$entity->label();
// Obtiene un array con todas las propiedades de la entidad
$entity->toArray();
// Obtiene el objeto URL que apunta a la entidad
$entity->toUrl();
// Obtiene el enlace HTML que apunta a la entidad
$entity->toLink();
```

## EntityTypeManager y almacén de entidades

 - Permite gestionar entidades.
 - Servicio: `entity_type.manager`
 - Clase: [EntityTypeManager](https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Entity!EntityTypeManager.p
hp/class/EntityTypeManager/8)









