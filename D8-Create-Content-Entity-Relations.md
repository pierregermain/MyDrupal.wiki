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

First enable the module. After that:

1. Create the Fields with the UI.
2. Create the Entity Relations with the UI.
3. Export the configuration files that you created with the UI.

Let them in the following path:

```
$ pwd
/app/web/modules/custom/customentity/config
$ ls -1
field.field.color.color.field_color_structure.yml
field.field.color.color.field_value.yml
field.field.colorstructure.colorstructure.field_value.yml
field.field.product.product.field_color.yml
field.storage.color.field_color_structure.yml
field.storage.color.field_value.yml
field.storage.colorstructure.field_value.yml
field.storage.product.field_color.yml
```

4. Import the yml files with drupal console

```
drupal config:import  \
--file=/app/web/modules/custom/customentity/config/field.field.colorstructure.colorstructure.field_value.yml

drupal config:import  \
--file=/app/web/modules/custom/customentity/config/field.storage.colorstructure.field_value.yml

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


