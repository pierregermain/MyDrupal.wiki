- [Introducción](#introducción)
	- [Tipos de Entidades](#tipos-de-entidades)
	- [Tipo Entidad (Entity Type)](#tipo-entidad-entity-type)
	- [Bundles](#bundles)
- [Operaciones CRUD sobre Entity API](#operaciones-crud-sobre-entity-api)
	- [Comprobación del Objeto Entity](#comprobación-del-objeto-entity)
	- [Obtener Información](#obtener-información)
	- [EntityTypeManager y almacén de entidades](#entitytypemanager-y-almacén-de-entidades)
		- [Carga de Entidades](#carga-de-entidades)
		- [Crear y actualizar entidades](#crear-y-actualizar-entidades)
		- [Eliminar entidades](#eliminar-entidades)
		- [Control de accesso a entidades](#control-de-accesso-a-entidades)
		- [Acceso a valores de campos](#acceso-a-valores-de-campos)
	- [Acceso a entidades con entityQuery](#acceso-a-entidades-con-entityquery)
- [Entidades de configuración](#entidades-de-configuración)

# Introducción

## Tipos de Entidades

 - Configuration Entity: 
    - No tienen campos
    - Usan el sistema de configuración para almacenar los datos (similar a configuracion API)
 - Content Entity

[Diagrama de tipo de Entidades](https://www.drupal.org/files/classDrupal_Entities.png)

## Tipo Entidad (Entity Type)

 - Directorio: `/src/Entity`
 - Annotation: `@EntityType`

## Bundles

Ejemplo: bundle *article* de entity *Node*

# Operaciones CRUD sobre Entity API

## Comprobación del Objeto Entity

```
// Comprueba si es una entidad
if ($entity instanceof \Drupal\Core\Entity\EntityInterface) {...}

// Comprueba si es una entidad de contenido
if ($entity instanceof \Drupal\Core\Entity\ContentEntityInterface) {...}

// Comprueba si es una entidad de configuración
if ($entity instanceof \Drupal\Core\Config\Entity\ConfigEntityInterface) {...}

// Comprueba si es una entidad de tipo Node
if ($entity instanceof \Drupal\node\NodeInterface) {...}
```

```
// Obtener el tipo de entidad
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
 - Clase: [EntityTypeManager](https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Entity!EntityTypeManager.php/class/EntityTypeManager/8)

Obtener el almacén de entidades:
```
$node_storage = \Drupal::entityTypeManager()->getStorage('node');
$user_storage = \Drupal::entityTypeManager()->getStorage('user');
```

### Carga de Entidades

```
// Carga por nid
$node = $node_storage->load(1);

// Carga por varios nids
$selected_users = [4, 13, 27];
$accounts = $user_storage->loadMultiple($selected_users);

// Carga de usuario buscando por campos
$accounts = $user_storage->loadByProperties(['name' => $username,
'status' => 1]);
```

Hook que se ejecuta al cargar una entidad en drupal:
```
hook_ENTITY_TYPE_load($entities)
```

### Crear y actualizar entidades

```
// Creación de un nodo
$node = $node_storage->create([
  'type' => 'article',
  'title' => 'Sample node'
]);

// Creación de un usuario
$new_user = $user_storage->create([
  'name' => 'test_user',
  'mail' => 'foo@example.com',
  'pass' => '123456',
]);

// Guardar los datos
$new_user->save();
```

Forzar que la entidad se creé cómo nueva (por ejemplo al importar datos a la DB):
```
$entity->enforceIsNew(),
```

Hooks que se ejecuta al crear una entidad:

```
/**
 * Implements hook_ENTITY_TYPE_create() for node.
 */
function mymodule_node_create(\Drupal\Core\Entity\EntityInterface $entity) {
  //dpm($entity);
  \Drupal::logger('mymodule')->info('Node created: @label',
    ['@label' => $entity->label()]);
}
```

```
/**
 * Implements hook_ENTITY_TYPE_create() for user.
 */
function mymodule_user_create(EntityInterface $entity) {
  //dpm($entity);
  \Drupal::logger('mymodule')->info('User created');
}
```

Otros hooks:
 - hook_ENTITY_TYPE_presave($entity)
 - hook_ENTITY_TYPE_insert($entity)
 - hook_ENTITY_TYPE_update($entity)

### Eliminar entidades

```
$node_storage->delete([$id1 => $entity1, $id2 => $entity2]);
```

```
$entity->delete();
```

Hooks:
 - hook_ENTITY_TYPE_predelete($entity)
 - hook_ENTITY_TYPE_delete($entity)

### Control de accesso a entidades

[Entity::access($operation, AccountInterface $account = NULL, $return_as_object = FALSE)](https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Entity!Entity.php/function/Entity::access/8)

 - $operation. Indicamos la operación a evaluar: 'create', 'view', 'edit', 'delete'.
 - $account. Si no se indica una cuenta de usuario, se evaluará sobre el usuario actual.


```
if ($entity->access('view')) {
}
```

```
$access_control_handler = \Drupal::entityTypeManager()->getAccessControlHandler('node');
if (($account->hasPermission('add content to books') &&
  $access_control_handler->createAccess('book'){
}
```

### Acceso a valores de campos


```
$entity->get("FIELD")->getValue();
```

 - Siempre devuelve un array

```
// valor del campo
$body[0]['value'];
// resumen
$body[0]['summary'];
// formato
$body[0]['format'];
```

Acceder a taxonomía de nodo:

```
$terms = $node->get('field_tags')->getValue();
$term_storage = \Drupal::entityTypeManager()->getStorage('taxonomy_term');
foreach($terms as $term_id) {
  $term = $term_storage->load($term_id['target_id']);
  dpm($term->label());
}
```

## Acceso a entidades con entityQuery

 - formato similar a consultas contra la db

```
$query = \Drupal::entityQuery('node')
->condition('status', 1)
->condition('type', 'article')
->range(0,5)
->sort('changed', 'DESC');
$entity_ids = $query->execute();
```

# Entidades de configuración
















