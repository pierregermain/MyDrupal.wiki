# Example 0: Using Drupal Console (under lando)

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

```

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
```

```
```
2. Entity Relation Field

```
```

```
```

##### Product Field

```
```

```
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


