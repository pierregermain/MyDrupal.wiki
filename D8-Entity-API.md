# Drupal 8 Entity API

## Info from Drupal.org

[Original Link](https://www.drupal.org/docs/8/api/entity-api/introduction-to-entity-api-in-drupal-8)

---

# Info from the Book "Drupal 8 Module Development"

## Getting Data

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


