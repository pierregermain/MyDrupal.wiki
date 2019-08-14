# Entity Query with dates 

## Get past ids
```
$field = 'field_name';
$now = date('Y-m-d', time());

// Get past ids using entityQuery.
$ids = \Drupal::entityQuery('entity_type')
  ->condition($field, $now, '<=')
  ->execute();
```