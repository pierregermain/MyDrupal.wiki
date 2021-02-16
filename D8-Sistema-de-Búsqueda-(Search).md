- [Introducción](#introducción)
- [Módulo Search](#módulo-search)
- [Formas de modificar búsqueda pragmáticamente](#formas-de-modificar-búsqueda-pragmáticamente)
	- [1. Usando hooks para búsqueda de nodos](#1-usando-hooks-para-búsqueda-de-nodos)
		- [A) hook_node_update_index](#a-hook_node_update_index)
		- [B) hook_node_search_result()](#b-hook_node_search_result)
			- [Modificación del twig](#modificación-del-twig)
	- [2. Páginas de búsquedas personalizadas](#2-páginas-de-búsquedas-personalizadas)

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

### A) hook_node_update_index

 - Actúa cuando el nodo está siendo indexado
 - API: https://api.drupal.org/api/drupal/core!modules!node!node.api.php/function/hook_node_update_index/8

Ejemplo: Queremos modificar la busqueda de tal forma cuando un nodo tenga la popiedad "Promoted" activada, y busquemos la cadena "promocionado" salgan en el resultado de búsquedas dichos nodos. Mola!


```
/**
 * Implements hook_node_update_index().
 */
function mymodule_node_update_index(\Drupal\node\NodeInterface $node) {
  if($node->isPromoted()) {
    return 'promocionado';
  }
}
```

**OJO**: Para que tome los cambios hay que reindexar y ejecutar el cron!

### B) hook_node_search_result()

 - Actúa cuando el nodo está siendo mostrado como resultado de una búsqueda.
 - API: https://api.drupal.org/api/drupal/core!modules!node!node.api.php/function/hook_node_search_result/8

Ejemplo: Añadir un texto a los resultados de búsqueda

```
/**
 * Implements hook_node_search_result().
 */
function mymodule_node_search_result(\Drupal\node\NodeInterface $node) {
  if($node->isPromoted()) {
    return ['promoted_content' => t('Promoted content')];
  }
}
```
#### Modificación del twig

 - Fichero origin: `/core/modules/search/templates/search-result.html.twig`
 - Podemos acceder ahora a `{{ info_split.promoted_content }}`
 - Se copiaría a nuestro tema activo

```
...
  {% if (info_split.promoted_content) %}
    <span class="info-promoted-content">
      [{{ info_split.promoted_content }}]
    </span>
  {% endif %}
...

```


## 2. Páginas de búsquedas personalizadas

 - Tipo de Plugin: @SearchPlugin

Se puede extender una de las siguientes dos clases:
 - 1. [SearchPluginBase](https://api.drupal.org/api/drupal/core!modules!search!src!Plugin!SearchPluginBase.php/class/SearchPluginBase/8) para búsquedas simples
 - 2. [ConfigurableSearchPluginBase](https://api.drupal.org/api/drupal/core!modules!search!src!Plugin!ConfigurableSearchPluginBase.php/class/ConfigurableSearchPluginBase/8) para poder hacer configuraciones en la UI de la búsqueda

### Búsqueda simple con SearchPluginBase

 - Sólo necesitamos implementar el execute

```

```




