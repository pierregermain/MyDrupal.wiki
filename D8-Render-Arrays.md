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

So, to define instanciate an `item_list` we would do 

```
$list = array(
  '#theme' = 'item_list',
  '#title' => Drupal::t('A list of items'),
  '#items' => array(
    array('value' => Drupal::t('Item one')),
    array('value' => Drupal::t('Item two'), 'attributes' => array('class' => 'blue')),
  ),
  '#attributes' => array('class' => array('my-item-list')),
);
```

# Render Elements

They are shortcuts to render elements. Ex.) Links and Forms.

We use the #type to render predefined elements.

[api](https://api.drupal.org/api/drupal/elements/8.7.x)

# Output content with template files

Example:

### From the controller

```
$build['marquee'] = [
  '#theme' => 'render_example_marquee',
  '#content' => $this->t('Hello world!'),
  '#attributes' => [
    'class' => ['my-marquee-element'],
    'direction' => 'right',
  ],
];
```

### From the theme hook


```
/**
 * Implements hook_theme().
 */
function render_example_theme() {
  return [
    'render_example_marquee' => [
      'variables' => [
        'content' => '',
        'attributes' => array(),
      ],
    ],
  ];
}
```

### From the twig file

```
{#
/**
 * @file
 * Default theme implementation for the marquee render element.
 *
 * Available variables:
 * - attributes: Attributes for the marquee tag.
 * - content: The text to display within the marquee tag.
 *
 * @ingroup themeable
 * @ingroup render_example
 */
#}
<marquee{{ attributes }}>{{ content }}</marquee>
```

### From the theme preprocess

```
function template_preprocess_render_example_marquee(&$variables) {
  // The $variables array contains the same keys as in the hook_theme() implementation
  // by default. Any new values added will be new variables available in the
  // template file.
  $variables['direction'] = $variables['attributes']['direction'];
  // Convert attributes to a proper \Drupal\Core\Template\Attribute object.
  $variables['attributes'] = new Attribute($variables['attributes']);
}
```


