# Drupal 8 Entity API

Las entidades se programan a través de la Entity API, y los campos a través de la Field API.
Nuestro objetivo en Drupal 8 será programar más tipos de entidades y menos
tipos de contenido.

---

**(this is a stub)**

**[---> Link to cheat sheat <---](https://www.metaltoad.com/blog/drupal-8-entity-api-cheat-sheet)**

---

# [Introduction](https://www.drupal.org/docs/8/api/entity-api/introduction-to-entity-api-in-drupal-8)

2 types of methods (available extending Interfaces):
 - Generic: `$entity->id()`
 - Entity *type*: `$node->getTitle()`

2 types of Entity Types:
 - [Configuration Entity](https://www.drupal.org/docs/8/api/entity-api/configuration-entity)
 - [Content Entity](https://www.drupal.org/docs/8/api/entity-api/content-entity)
   - [Building](https://www.drupal.org/docs/8/api/entity-api/create-a-custom-content-entity) a Content Entity without Bundle.
   - Creating a custom [content type](https://www.drupal.org/docs/8/api/entity-api/creating-a-custom-content-type-in-drupal-8) that has 2 fields.
     - [Adding a field](https://www.drupal.org/docs/8/api/entity-api/programming-custom-fields-into-your-content-type) to that custom content type: Add them with the UI, [export them](https://www.drupal.org/docs/8/api/entity-api/using-the-ui-to-export-the-code-for-your-custom-fields) and lastly modify the yml files created.

About Bundles:
 - They are Configuration Entities to enhance a Content Entity.
 - Example: `Article` and `Basic Page` are Node Bundles.
 - More [info](https://www.drupal.org/docs/8/api/entity-api/bundles)

About [Annotations](https://www.drupal.org/docs/8/api/entity-api/structure-of-an-entity-annotation):
 - You will need to use them when creating a Entity Type.
 - At runtime D8 uses the *doctrine annotation parser* to turn the Entity into an PHP Object.

About [Handlers](https://www.drupal.org/docs/8/api/entity-api/handlers):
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


# [Entity Types](https://www.drupal.org/docs/8/api/entity-api/entity-types)

 - They are [typed objects](https://en.wikipedia.org/wiki/Type_class) defining a class that can be instanciated. 

 - Namespace: `\Drupal\[module_name]\Entity`
 - Directory: `src/Entity`
 - Annotations to be used: (\Drupal\Core\Entity\Annotation\EntityType)[https://api.drupal.org/api/drupal/core%21lib%21Drupal%21Core%21Entity%21Annotation%21EntityType.php/class/EntityType/8]
 - Naming: Entity type names should be prefixed with the module name if the entity type and module name aren't the same.
 - Interfaces: [type hint]()functions and methods with Interfaces instead of classes.
     - Use descriptive method names starting with get/set/is only where needed. For example to access `$node->status` you will use `$node->isPublished()`
 - Discoverability: Don't forget the `id` annotation key. 

Have a look at the[Node Entity](https://api.drupal.org/api/drupal/core%21modules%21node%21src%21Entity%21Node.php/class/Node/8.2.x)

Have a look at [Drupal 8 Entities Diagram](https://www.drupal.org/files/classDrupal_Entities.png)

# Working with the Entity API

 - Generic methods:

    ```
    Entity::create()
    Entity::load()
    Entity::save()
    Entity::id()
    Entity::bundle()
    Entity::isNew()
    Entity::label()
    ```
 - More methods:

    ```
    $entity->toUrl()->toString();
    $entity->access();
    ```
More [info](https://www.drupal.org/docs/8/api/entity-api/working-with-the-entity-api)

 - Entity API implements [Typed Data](https://www.drupal.org/node/1794140)
    - [Examples](https://www.drupal.org/docs/8/api/entity-api/entity-api-implements-typed-data-api)
 - Example of a [Content Entity](https://www.drupal.org/docs/8/api/entity-api/creating-a-content-entity-type-in-drupal-8)
 - Example of [Field Definition](https://www.drupal.org/docs/8/api/entity-api/defining-and-using-content-entity-field-definitions)
    - Type of [Fields, Widgets and Formatters](https://www.drupal.org/docs/8/api/entity-api/fieldtypes-fieldwidgets-and-fieldformatters)
    - Creating a [custom field](https://www.drupal.org/docs/8/api/entity-api/upgrading-code-snippets-module-to-drupal-8-creating-a-custom-field)
    - Creating [Computed Fields](https://www.drupal.org/docs/8/api/entity-api/dynamicvirtual-field-values-using-computed-field-property-classes)
 - Entities and [multilang](https://www.drupal.org/docs/8/api/entity-api/entity-translation-api)
 - About [Displays](https://www.drupal.org/docs/8/api/entity-api/display-modes-view-modes-and-form-modes)
 - Make a Entity [searchable](https://www.drupal.org/docs/8/api/entity-api/making-the-content-entity-searchable)
 - Make a Entity [revisionable](https://www.drupal.org/docs/8/api/entity-api/making-an-entity-revisionable) and [publishable](https://www.drupal.org/docs/8/api/entity-api/converting-a-content-entity-type-to-be-revisionable-and-publishable)



---

# Your own custom entity and plugin type

TODO: Insert data from the book

---

# Info from the Book "Drupal 8 Module Development"

 - Have a look at this [readme](https://github.com/pierregermain/MyDrupal/tree/master/d8/hello_world)
 - original code at [packtpublishing](https://github.com/PacktPublishing/Drupal-8-Module-Development)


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


