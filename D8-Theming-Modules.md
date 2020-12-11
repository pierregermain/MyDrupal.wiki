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

## Propiedades más usadas:

### #type
### #theme
Plantilla a ser usada para renderizar
### #markup
### #plain_text
### #allowed_tags
para limitar las etiquetas HTML posibles en una cadena añadida a través de #markup
### #prefix/#suffix
### #pre_render
Funciones a ser ejecutadas antes de renderizar.
### #post_render
Funciones que actúan sobre el html generado
### #theme_wrappers

# Servicio Renderer

 - Servicio: renderer
 - Clase [Renderer](https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Render!Renderer.php/class/
Renderer/8)

Una vez inyectado podemos usar: `$this->renderer->render($build);`

# Elementos Hijos

```
  public function renderChildren() {
    $list = ['Item 1', 'Item 2', 'Item 3'];
    $build = [
      'container' => [
        '#prefix' => '<div id="container">',
        '#suffix' => '</div>',
        '#markup' => $this->t('This is a container div'),
        'list' => [
          '#theme' => 'item_list',
          '#title' => $this->t('List of items'),
          '#list_type' => 'ol',
          '#items' => $list,
        ],
      ],
    ];
    return $build;
```

Esto nos devuelve

```
<div id="container">This is a container div
    <div class="item-list">
        <h3>Lista de ítems</h3>
        <ol>
            <li>Item 1</li>
            <li>Item 2</li>
            <li>Item 3</li>
        </ol>
    </div>
</div>
```

# Más información sobre arrays renderizables:

https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Render!Renderer.php/functi
on/Renderer::render/8
https://www.drupal.org/docs/8/api/render-api/render-arrays

Introducción al sistema de temas
https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Render!theme.api.php/grou
p/themeable/8

Render API
https://api.drupal.org/api/drupal/core!lib!Drupal!Core1Render!theme.api.php/gro
up/theme_render/8

Clase RenderElement
https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Render!Element!RenderEle
ment.php/class/RenderElement/8

Caché de arrays renderizables
https://www.drupal.org/docs/8/api/render-api/cacheability-of-render-arrays




