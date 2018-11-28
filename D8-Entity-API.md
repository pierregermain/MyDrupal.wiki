# Drupal 8 Entity API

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
$query
 ->condition('type', 'article')
 ->range(0,10)
 ->sort('created', 'DESC');
$ids = $query->execute();
```
More info at the `QueryInterface` class (especially the `condition()` method.


