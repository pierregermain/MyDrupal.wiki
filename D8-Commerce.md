Understand:
 - Product Attributes & Variations https://drupalcommerce.org/user-guide/product-attributes-variations

# Get publication entities

```
  function getPublicationsEntities() {

    // Get the entities ID
    $bundle = 'publication';
    $query = \Drupal::entityQuery('commerce_product');
    $query->condition('type', $bundle);
    $entity_ids = $query->execute();
    // Load the entity
    $entities = \Drupal::entityTypeManager()->getStorage('commerce_product')->loadMultiple($entity_ids);

    return $entities;
  }
```