# Drupal 8 Entity API

(this is a stub)

# Info from Drupal.org

[Original Link](https://www.drupal.org/docs/8/api/entity-api/introduction-to-entity-api-in-drupal-8)

2 types of methods (available extending Interfaces):
 - Generic: `$entity->id()`
 - Entity *type*: `$node->getTitle()`

2 types of Entity Types:
 - Configuration Entity
 - Content Entity:

About Bundles:
 - They are Configuration Entities to enhance a Content Entity.

About Annotations:
 - You will need to use them when creating a Entity Type.
 - At runtime D8 uses the *doctrine annotation parser* to turn the Entity into an PHP Object.

About Handlers:
 - Defined in the Entity Annotation
 - Common Handlers:
   - Storage Handler `"storage" = "Drupal\node\NodeStorage",`
   - Form Handler
   ```
   "form" = {
   "add" = "Drupal\block\BlockForm",
   "edit" = "Drupal\block\BlockForm",
   "delete" = "Drupal\block\Form\BlockDeleteForm",
   }
   ```
   - View builder `"view_builder" = "Drupal\node\NodeViewBuilder",`
   - List builder
   - Route provider
   - Access
   - Views data
   - Storage schema
   - Translation

About Links
 - Defined in the Entity Annotation (Content and Configuration)
 - To make these links accessible:
    - your module will need to implement its own routing.yml file
    - or use a `route_provider` handler in the entity annotation.








---

# Info from the Book "Drupal 8 Module Development"

(Have a look at this [readme](https://github.com/pierregermain/MyDrupal/tree/master/d8/hello_world))

## Getting Data from Entities

We use the `entity.query` service (`QueryFactory`) to get our data.

### Method 1 using entity.query service

```
$query = \Drupal::entityQuery('node');
```
where `node` is the entity type

### Method 2 using the entity_type.manager service

```
\Drupal::entityTypeManager()->getStorage('node')->getQuery();
```

## Build Queries

```
// Example 1
$query
 ->condition('type', 'article')
 ->range(0,10)
 ->sort('created', 'DESC');
$ids = $query->execute();

// Example 2
$query
 ->condition('type', ['article', 'page'], 'IN');
$or = $query->orConditionGroup()
 ->condition('title', 'Drupal', 'CONTAINS')
$query->condition($or);
$ids = $query->execute();

```
More info at the `QueryInterface` class (especially the `condition()` method.
Important: Queries for the Node entity take access restrictions into account using the context.


