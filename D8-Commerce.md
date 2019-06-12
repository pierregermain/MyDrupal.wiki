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

# Query Orders

```
    // Get orders using entityQuery
    $order_ids = \Drupal::entityQuery('commerce_order')
      ->condition('order_id', $order_id)
      ->condition('state', $state)
      ->execute();

    // Now we work with the found order
    foreach ($order_ids as $order_id) {

      // Load entity
      $order = \Drupal\commerce_order\Entity\Order::load($order_id);
      drupal_set_message('Order Number: ' . $order->getOrderNumber());
      drupal_set_message('Order State: ' . $order->getState()->getID());
      $timestamp = $order->getChangedTime();
      drupal_set_message('Timestamp: ' . date('Y/m/d - H:i:s', $timestamp));

      drupal_set_message('**** We could change now the timestamp, List of fields ****');

      // Change Timestamp
      $order->setChangedTime(time());
      $order->set('state', 'fulfillment')->save();

}
```

# Query Product Variations

```
    // Get ids using entityQuery.
    $ids = \Drupal::entityQuery('commerce_product_variation')
      ->condition('field_newsletter_diffusion_date', $today)
      ->execute();

    // Now we work with the found ids.
    foreach ($ids as $id) {
      // Load entity
      $entity = \Drupal\commerce_product\Entity\ProductVariation::load($id);

    }