# Introducción
 - Para activar búsquedas en Drupal hay que activar el módulo **Search**.
 - Cron realiza la indexación de nuestro sitio.

# Módulo Search

Tablas:

 - 'search_dataset': Elementos a ser buscados. Si el campo "reindex" es 0 significa que el elemento no debe ser reindexado.
 - 'search_index': Asocia Elementos de search_dataset con palabras
 - 'search_total'. Almacena la "cantidad" de apariciones de cada palabra del índice.

# Formas de modificar búsqueda pragmáticamente

## 1. Usando hooks para búsqueda de nodos

Hooks asociados a la búsqueda de nodos:
 - hook_node_update_index()
 - hook_node_search_result()

- tendremos que implementar estos hooks cuando se desea indexar información no visible.

### hook_node_update_index

 - Actúa cuando el nodo está siendo indexado
 - Link API: [hook_node_update_index](https://api.drupal.org/api/drupal/core!modules!node!node.api.php/function/hook_node_update_index/8): 
 - Definición Hook: hook_node_update_index(\Drupal\node\NodeInterface $node)

Ejemplo: Queremos modificar la busqueda de tal forma cuando un nodo tenga la popiedad "Promoted" activada, y busquemos la cadena "promocionado" salgan en el resultado de búsquedas dichos nodos. Mola!


```
/**
 * Implements hook_node_update_index().
 */
function forcontu_search_node_update_index(\Drupal\node\NodeInterface $node) {
  if($node->isPromoted()) {
    return 'promocionado';
  }
}
```

**OJO**: Para que tome los cambios hay que reindexar y ejecutar el cron!

### hook_node_search_result()






## 2. Páginas de búsquedas personalizadas