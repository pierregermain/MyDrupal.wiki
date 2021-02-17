- [Introducción](#introducción)
- [Módulo Search](#módulo-search)
- [Formas de modificar búsqueda pragmáticamente](#formas-de-modificar-búsqueda-pragmáticamente)
	- [1. Usando hooks para búsqueda de nodos](#1-usando-hooks-para-búsqueda-de-nodos)
		- [A) hook_node_update_index](#a-hook_node_update_index)
		- [B) hook_node_search_result()](#b-hook_node_search_result)
			- [Modificación del twig](#modificación-del-twig)
	- [2. Páginas de búsquedas personalizadas](#2-páginas-de-búsquedas-personalizadas)
		- [Búsqueda simple con SearchPluginBase](#búsqueda-simple-con-searchpluginbase)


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
 - Ubicación: /src/Plugin/Search
 - con PagerSelectExtender paginamos los resultados en la select
 - con limit(3) limitamos los resultados por cada página.

Ejemplo: Ejecutar una búsqueda de usuarios con el rol "client".

Definimos el routing en /config/install/search.page.mymodule_clients_search.yml

```
langcode: en
status: true
dependencies:
  module:
    - mymodule
id: mymodule_clients_search
label: Clients
path: clients
weight: 1
plugin: mymodule_clients_search
configuration: { }
```

Definimos el Plugin

```
<?php

namespace Drupal\mymodule\Plugin\Search;

use Drupal\Core\Database\Connection;
use Drupal\Core\Entity\EntityTypeManagerInterface;
use Drupal\search\Plugin\SearchPluginBase;
use Symfony\Component\DependencyInjection\ContainerInterface;

/**
 * Executes a seach on users with role 'client'.
 *
 * @SearchPlugin(
 *
id = "mymodule_clients_search",
 *
title = @Translation("Clients search")
 * )
 */
class MymoduleClientsSearch extends SearchPluginBase {

  protected $database;

  protected $entityManager;

  public function __construct(Connection $database,
                              EntityTypeManagerInterface $entity_manager, array $configuration,
                              $plugin_id, $plugin_definition) {
    $this->database = $database;
    $this->entityManager = $entity_manager;
    parent::__construct($configuration, $plugin_id, $plugin_definition);
  }

  static public function create(ContainerInterface $container,
                                array $configuration, $plugin_id, $plugin_definition) {
    return new static(
      $container->get('database'),
      $container->get('entity.manager'),
      $configuration,
      $plugin_id,
      $plugin_definition
    );
  }

  /**
   * Execute the search.
   *
   * @return array
   *
   * A structured list of search results
   */
  public function execute() {
    $results = [];
    if (!$this->isSearchExecutable()) {
      return $results;
    }
    $keys = $this->keywords;
    $query = $this->database
      ->select('users_field_data', 'ufd')
      ->extend('Drupal\Core\Database\Query\PagerSelectExtender');
    $query->fields('ufd', ['uid']);
    $query->condition('default_langcode', 1);
    $query->condition('name', '%' . $keys . '%', 'LIKE')
      ->condition('status', 1);
    $query->join('user__roles', 'ur', 'ufd.uid = ur.entity_id');
    $query->condition('ur.roles_target_id', 'client');
    $uids = $query
      ->limit(3)
      ->execute()
      ->fetchCol();
    $accounts = $this->entityManager->getStorage('user')->loadMultiple($uids);
    foreach ($accounts as $account) {
      $result = [
        'title' => $account->getDisplayName() . ' ('
          . $account->getEmail() . ')',
        'link' => $account->url('canonical', ['absolute' => TRUE]),
      ];
      $results[] = $result;
    }
    return $results;
  }

}
```

Una vez instalado tendremos la oportunidad de configurar la búsqueda desde la UI en `/admin/config/search/pages/`




