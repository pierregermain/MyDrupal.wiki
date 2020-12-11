# Arrays Renderizables

 - Servicio: renderer
 - [Clase Renderer](https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Render!Renderer.php/class/Renderer/8)
 - Se encarga de convertir el array en html

Ejemplos cuando se llama a Renderer
 - Cuando un controlador devuelve una página.
 - Cuando un bloque devuelve su $build en su método build().
 - Cuando se devuelve $form al crear un formulario.

Ejemplo 1: Tabla
```
//Example 2: table
$header = ['Column 1', 'Column 2', 'Column 3'];
$rows[] = ['A', 'B', 'C'];
$rows[] = ['D', 'E', 'F'];
$build['forcontu_theming_table'] = [
  '#type' => 'table',
  '#header' => $header,
  '#rows' => $rows,
];
```

Ejemplo 2: Renderizar usando una plantilla (`item-list.html.twig`)
```
$list = ['Item 1', 'Item 2', 'Item 3'];
$build['forcontu_theming_list'] = [
  '#theme' => 'item_list',
  '#title' => $this->t('List of items'),
  '#list_type' => 'ol',
  '#items' => $list,
];

```

# Propiedades de los arrays renderizables
 - los arrays renderizables se componen de dos tipos de elementos: 
    - propiedades (properties): Empiezan con '#'. Describen cómo renderizar el array
    - hijos (children): Son arrays renderizables.

 - Los [elementos de formulario](https://github.com/pierregermain/MyDrupal/wiki/D8-Formularios---Elementos) son un subconjunto de los elementos renderizables.
