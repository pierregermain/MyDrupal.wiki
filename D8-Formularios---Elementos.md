# Propiedades

Documentación oficial:

 - [Propiedades genéricas](https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Render!Element!FormElement.php/class/FormElement/8)
 - [Propiedades de RenderElement](https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Render!Element!RenderElement.php/class/RenderElement/8)

Características:

 - Las propiedades empiezan por #

## Propiedades comunes

### #type

### #title, #title_display

```
'#title_display' => 'before',
'#title_display' => 'after',
'#title_display' => 'invisible', // ocultar title por css
'#title_display' => 'attribute', // hover para radios y checkboxes
```

### #description

### #default_value

### #disabled

```
'#disabled' => 'TRUE',
'#disabled' => 'FALSE',
```

### #required

### #access

Cuando es FALSE el elemento no se renderiza y se ignora totalmente a la hora de hacer el validate y el submit

### #field_prefix, #field_suffix, #prefix, #suffix

El contenido de #prefix y #suffix es más exterior

```
$form['user_email'] = [
  '#type' => 'email',
  '#title' => $this->t('User email'),
  '#description' => $this->t('Your email.'),
  '#field_prefix' => '<div class="field_prefix">',
  '#field_suffix' => '</div>',
  '#prefix' => '<div class="prefix">',
  '#suffix' => '</div>',
];
```
### #attributes

```
$form['user_email'] = [
  // ...
  '#attributes' => ['class' => ['highlighted', 'pierre']],
];
```

genera:

```
<input class="highlighted pierre ...>
```

### #id

Genera un id manual del elemento. Sólo se usa si el generado no nos convence

### #markup

Permite mostrar html en un #type de tipo 'item'

```
$form['comment'] = [
  '#type' => 'item',
  '#markup' => $this->t('Item element <strong>to add HTML</strong> into a Form.'),
];
```

Cuando un elemento no lleva #type se considera del tipo 'item'

```
$form['comment'] = [
'#markup' => $this->t('Item element <strong>to add HTML</strong> into a Form.'),
];
```

### #plain_text

Es similar a #markup, pero todo el texto se convierte a texto plano. Cuando se definen las dos propiedades, sólo se mostrará el texto de #plain_text.


### #weight 

## Elementos de agrupación


