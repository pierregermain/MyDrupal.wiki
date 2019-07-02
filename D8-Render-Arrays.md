[Drupalizeme](https://drupalize.me/tutorial/render-api-overview?p=2766)

## Two Main Parts:
1. Render arrays:
    - Render elements
    - Render caching
2. Render pipeline

## Render Element Properties:

 - `#markup` for simple HTML
 - `#theme` for using a template file
 - `#type` encapsulates complexity and will be tranformed to `#markup` or `#theme` automatically.

## Value Properties:
 - `#prefix`, `#title`, `#weight`

## Callable Properties:
 - `#pre_render`, `#post_render`

## Examples

For a link you will use:

```
$output = array(
  '#type' => 'link',
  '#title' => 'About',
  '#url' => 'about',
);
```
For using a `#item_list` this implementation is defined in the drupal_common_theme()

```
'item_list' => array(
  'variables' => array(
    'items' => array(),
    'title' => '',
    'list_type' => 'ul',
    'wrapper_attributes' => array(),
    'attributes' => array(),
    'empty' => NULL,
    'context' => array()
  ),
),
```