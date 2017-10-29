# Example 0: Using Drupal Console 

I did this example using the lando environment with Drupal 8.4

Steps:

### Create the Module

```
drupal generate:module  \
--module="customentity" \
--machine-name="customentity" \
--module-path="/modules/custom" \
--description="Custom Entity" \
--core="8.x" \
--package="Custom" \
--module-file \
--composer \
--test \
--twigtemplate \
--learning \
--uri="http://default" \
--no-interaction
```

### Create the Product Class

```
$ drupal generate:entity:content  \
--module="customentity" \
--entity-class="Product" \
--entity-name="product" \
--base-path="/admin/structure" \
--label="Product" \
--is-translatable \
--learning \
--uri="http://default" \
--no-interaction
```

### Create the Color Class

```
$ drupal generate:entity:content  \
--module="customentity" \
--entity-class="Color" \
--entity-name="color" \
--base-path="/admin/structure" \
--label="Color" \
--is-translatable \
--learning \
--uri="http://default" \
--no-interaction
```

### Create the Colorstructure Class

```
$ drupal generate:entity:content  \
--module="customentity" \
--entity-class="Colorstructure" \
--entity-name="colorstructure" \
--base-path="/admin/structure" \
--label="Colorstructure" \
--is-translatable \
--learning \
--uri="http://default" \
--no-interaction
```

### Create the Entity Relations and Fields

 - Create the Fields with the UI.
 - Create the Entity Relations with the UI.
 - Export Fields and Fields Storage with yml files.
 - Import the yml files with

##### Color Structure Fields

```
uuid: 135ddff5-ad43-45ae-958d-346632ffa737
langcode: en
status: true
dependencies:
  config:
    - field.storage.colorstructure.field_value
  module:
    - customentity
id: colorstructure.colorstructure.field_value
field_name: field_value
entity_type: colorstructure
bundle: colorstructure
label: Value
description: ''
required: false
translatable: false
default_value:
  -
    value: '000000'
default_value_callback: ''
settings: {  }
field_type: string
```

```
uuid: 548a16e8-0ec3-442b-8f3f-1daa3ab4b161
langcode: en
status: true
dependencies:
  module:
    - customentity
id: colorstructure.field_value
field_name: field_value
entity_type: colorstructure
type: string
settings:
  max_length: 6
  is_ascii: false
  case_sensitive: false
module: core
locked: false
cardinality: 1
translatable: true
indexes: {  }
persist_with_no_fields: false
custom_storage: false
```

##### Color Fields

1. Value Field

```
uuid: d86256af-f315-4bb0-b780-73360f82bedd
langcode: en
status: true
dependencies:
  config:
    - field.storage.color.field_value
  module:
    - customentity
id: color.color.field_value
field_name: field_value
entity_type: color
bundle: color
label: Value
description: ''
required: true
translatable: false
default_value:
  -
    value: '000000'
default_value_callback: ''
settings: {  }
field_type: string
```

```
uuid: 91d86479-560b-4fdf-8da4-f7e539c0f946
langcode: en
status: true
dependencies:
  module:
    - customentity
id: color.field_value
field_name: field_value
entity_type: color
type: string
settings:
  max_length: 6
  is_ascii: false
  case_sensitive: false
module: core
locked: false
cardinality: 1
translatable: true
indexes: {  }
persist_with_no_fields: false
custom_storage: false

```
2. Entity Relation Field

```
uuid: 259170f0-8319-4d95-87e7-2abf193eae1f
langcode: en
status: true
dependencies:
  config:
    - field.storage.color.field_color_structure
  module:
    - customentity
id: color.color.field_color_structure
field_name: field_color_structure
entity_type: color
bundle: color
label: 'Color Structure'
description: ''
required: true
translatable: false
default_value: {  }
default_value_callback: ''
settings:
  handler: 'default:colorstructure'
  handler_settings:
    target_bundles: null
    sort:
      field: _none
    auto_create: false
field_type: entity_reference

```

```
uuid: 6ccb0f51-4442-498b-ab65-9fe89d57df51
langcode: en
status: true
dependencies:
  module:
    - customentity
id: color.field_color_structure
field_name: field_color_structure
entity_type: color
type: entity_reference
settings:
  target_type: colorstructure
module: core
locked: false
cardinality: -1
translatable: true
indexes: {  }
persist_with_no_fields: false
custom_storage: false

```

##### Product Field

```
uuid: 845f9dca-8086-4ada-b90b-cd51bdfed054
langcode: en
status: true
dependencies:
  config:
    - field.storage.product.field_color
  module:
    - customentity
id: product.product.field_color
field_name: field_color
entity_type: product
bundle: product
label: Color
description: ''
required: true
translatable: false
default_value: {  }
default_value_callback: ''
settings:
  handler: 'default:color'
  handler_settings:
    target_bundles: null
    sort:
      field: _none
    auto_create: false
field_type: entity_reference

```

```
uuid: c98aeb14-71a9-4f29-8676-ca3f8ec86082
langcode: en
status: true
dependencies:
  module:
    - customentity
id: product.field_color
field_name: field_color
entity_type: product
type: entity_reference
settings:
  target_type: color
module: core
locked: false
cardinality: -1
translatable: true
indexes: {  }
persist_with_no_fields: false
custom_storage: false

```


### Enabling The Fields and the relations

```
$ drupal config:import:single
```

# More Info

With the following module we can see our Content Entity Relations  
https://www.drupal.org/project/erd

Maybe nice tutorials  
https://www.agoradesign.at/blog/how-create-custom-entities-bundle-support-drupal-8  
https://docs.acquia.com/article/lesson-41-entities-content-entities-and-configuration-entities 
https://docs.acquia.com/articles/drupal-8-fields-entities   
https://wunder.io/blog/configuration-entities-in-drupal-8/2014-07-14  
https://www.drupal.org/node/1809494  
https://www.drupal.org/docs/8/api/entity-api/creating-a-content-entity-type-in-drupal-8  

About bundles  
https://www.drupal.org/node/2143499









# Example 1: Using the content_entity_example

## Creating the 1st Content Entity using the examples module

First Steps:

1. Open the content_entity_example from the examples module
1. Install & Uninstall content_entity_example
2. Rename 'Contact' and 'contact' to your Entity Type name
3. Rename 'Contact' on the *examples.module*
1. Install & Uninstall content_entity_example

Now do some changes

1. Change the Annotation for label in the EntityName class

# Creating the 2nd Content Entity using a relation to the 1st one

First Steps:

1. Duplicate the EntityName* files
2. Define new configurations for your Entity in the *yml files
3. Remove / Add Fields needed

Define the Entity Relation

(...)

# Example 2: Using the config_entity_example


