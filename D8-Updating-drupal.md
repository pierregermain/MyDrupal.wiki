- [Funciones de actualización](#funciones-de-actualización)
	- [Función hook_update_N()](#función-hook_update_n)
- [Actualización de entidades y campos](#actualización-de-entidades-y-campos)
	- [Actualización de campos](#actualización-de-campos)
		- [Cambio en la definición del tipo de campo](#cambio-en-la-definición-del-tipo-de-campo)
		- [Cambio en la configuración de un campo](#cambio-en-la-configuración-de-un-campo)
	- [Actualización de entidades](#actualización-de-entidades)
		- [Cambios en la presentación de la entidad](#cambios-en-la-presentación-de-la-entidad)
		- [Configuración del formulario de edición de la entidad](#configuración-del-formulario-de-edición-de-la-entidad)
- [Actualización de configuración](#actualización-de-configuración)
- [Actualización de la base de datos](#actualización-de-la-base-de-datos)
- [Hazlo desde la consola](#hazlo-desde-la-consola)
- [Misc](#misc)
	- [Sub heading 01](#sub-heading-01)
	- [Sub heading 02](#sub-heading-02)
- [Heading 02](#heading-02)
	- [Sub heading 03](#sub-heading-03)
- [single inline code line](#single-inline-code-line)
- [`multiple` inline `code lines`](#multiple-inline-code-lines)


# Funciones de actualización

Algunas modificaciones que se realizan en un módulo requieren programar una actualización. Debemos identificar los cambios en el modelo de datos:
- Cambios de configuración en entidades y campos. Por ejemplo, si un campo cambia de un tipo a otro.
- Cambios en los esquemas de configuración.
- Cambios en la definición de las tablas de la base de datos.

## Función hook_update_N()

 - Se ejecuta al ejecutar update.php entre versiones menores de drupal.
 - Las funciones de actualización se implementan en el archivo .install del módulo
 - https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Extension!module.api.php/function/hook_update_N/8


 - En cada implementación de la función debemos especificar el valor de N, formado por 4 dígitos con la siguiente estructura: ABCC.
    - A. El primer dígito se corresponde con la versión de Drupal: 8. Cuando lleguemos a Drupal 10 se podrán usar 2 dígitos.
    - B. El segundo dígito se corresponde con la versión del módulo. Por ejemplo, para la versión 8.x-1.* el valor es 1, y para la versión 8.x-2.* el valor es 2. Los módulos personalizados y contribuidos tienen su propio número de versión independiente del núcleo, mientras que los módulos incluidos en el núcleo tienen la misma versión del núcleo.
    - CC. Secuencia, comenzando en 01, que indica el orden de las actualizaciones.


Ejemplo: Módulo mymodule

```
function mymodule_update_8101() {
//Primera actualización para la versión 8.x-1.x del módulo
}
function mymodule_update_8102() {
//Segunda actualización para la versión 8.x-1.x del módulo
}
function mymodule_update_8201() {
//Primera actualización para la versión 8.x-2.x del módulo
}
```

La ejecución de las funciones de actualización se realizará secuencialmente, a partir
de la versión del módulo instalado. Según el ejemplo anterior, si instalamos el
módulo en la versión 8.x-2.x, se aplicarán todas las funciones de actualización.

Supongamos que se lanza una nueva versión del módulo que incluye, además de
las anteriores, la siguiente función de actualización:

```
function example_module_update_8202() {
//Segunda actualización para la versión 8.x-2.x del módulo
}
```

Si actualizamos el módulo, solo se tendrán en cuenta las funciones de actualización
que no se hayan ejecutado con anterioridad (en este caso la 8202). Para que esto
sea posible, el sistema mantiene un registro de todas las funciones de actualización
que se han aplicado, por lo que las funciones ya implementadas nunca deben ser
renumeradas (ni modificadas).

La programación de funciones de actualización es muy delicada y se tienen que
tener en cuenta una serie de recomendaciones, que puedes consultar aquí:

https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Extension!module.api.php/function/hook_update_N/8#sec_notes

# Actualización de entidades y campos


https://www.drupal.org/docs/8/api/update-api/updating-entities-and-fields-in-drupal-8

## Actualización de campos

### Cambio en la definición del tipo de campo

Se actua sobre FieldStorageConfig

https://api.drupal.org/api/drupal/core!modules!field!src!Entity!FieldStorageConfig.php/class/FieldStorageConfig/8


Ejemplo: Cambio el tipo (type) de los campos de tipo 'foo' a 'bar'.


```
$field_storage_configs = \Drupal::entityTypeManager()->getStorage('field_storage_config')->loadByProperties(['type' => 'foo']);
foreach ($field_storage_configs as $field_storage) {
  $new_field_storage = $field_storage->toArray();
  $new_field_storage['type'] = 'bar';
  $new_field_storage['module'] = 'mymodule';
  $new_field_storage = FieldStorageConfig::create($new_field_storage);
  $new_field_storage->original = $new_field_storage;
  $new_field_storage->enforceIsNew(FALSE);
  $new_field_storage->save();
}
```

### Cambio en la configuración de un campo

Se actúa sobre FieldConfig

https://api.drupal.org/api/drupal/core!modules!field!src!Entity!FieldConfig.php/class/FieldConfig/8

Ejemplo: cambiamos el tipo del campo 'field_tags', y establecemos algunas opciones de configuración:


```
$fields = \Drupal::entityTypeManager()->getStorage('field_config')->loadByProperties(['field_name' => 'field_tags']);
foreach ($fields as $field) {
  $new_field = $field->toArray();
  $new_field['field_type'] = 'entity_reference';
  $new_field['settings'] = [
    'handler' => 'default:taxonomy_term',
    'handler_settings' => [
      'target_bundles' => [
        $vocabulary_name => $vocabulary_name
      ],
      'auto_create' => TRUE,
    ],
  ];
  $new_field = FieldConfig::create($new_field);
  $new_field->original = $field;
  $new_field->enforceIsNew(FALSE);
  $new_field->save();
}
```

## Actualización de entidades

### Cambios en la presentación de la entidad

```
    $properties = [
      'targetEntityType' => 'node',
      'bundle' => 'article'
    ];
    $view_displays = \Drupal::entityTypeManager()->getStorage('entity_view_display')->loadByProperties($properties);
    foreach ($view_displays as $view_display) {
      $component = $view_display->getComponent('field_tags');
      $settings = [
        'link' => TRUE,
      ];
      $view_display->setComponent('field_tags', [
          'settings' => $settings,
        ] + $component)->save();
    }

```

### Configuración del formulario de edición de la entidad

```
$properties = [
      'targetEntityType' => 'node',
      'bundle' => 'article'
];
$form_displays = \Drupal::entityTypeManager()->getStorage('entity_form_display')->loadByProperties($properties);
foreach ($form_displays as $form_display) {
  $component = $form_display->getComponent('field_tags');
  $form_display->setComponent('field_tags', [
      'settings' => [
        'match_operator' => 'STARTS_WITH',
      ],
    ] + $component)->save();
}
```

# Actualización de configuración

Libro III p.377


# Actualización de la base de datos

Libro III p.279

# Hazlo desde la consola

```
drush updatedb-status
drush updatedb
drush updatedb --entity-updates
```

```
drupal update:debug
drupal module:update
drupal update:execute
```

```
drupal generate:update
```











# Misc

[Resizing Fields in Drupal 8 Without Losing Data](https://evolvingweb.ca/blog/resizing-fields-drupal-8-without-losing-data)