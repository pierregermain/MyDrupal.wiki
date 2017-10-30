# Example 1: Using Drupal Console 

I did this example using the [lando](https://github.com/lando/lando) environment with Drupal 8.4

When finished we will have 3 Entities. The relationship between them will be like this:

![custom entities](https://github.com/pierregermain/MyDrupal/raw/master/d8/customentity/Entity-Relation-Diagram.png)

You can make this kind of graphics with [Entity-Relation-Diagram](https://www.drupal.org/project/erd)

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
### Creating Extra Fields

We need 2 new fields called *Value* in the following entities:
 - Color Structure
 - Color

To make that happen you will need to add these fields to the following files:
 - Color.php
 - Colorstructure.php

Just have a good understanding how the *name* field is created because you will use the same principle. So on both files you will need to add:
 - the field to the annotations
 - create getters and setters for that field
 - create the *$field['value'] field instance

### Creating the Entity Relations

###### Adding the relation to the Color Entity:

We will first add a relation form the *Color* entity to the *Colorstructure* entity.
Have a deep look on how it is done with the *user_id* and then you will be able to create your relationship. So you will do the following:
 - add the field to the annotations
 - create the getters and setters for that field
 - create the *$field['colorstructure'] field instance 

###### Adding the relation to the Product Entity:

Just as for the Color Entity, but this time you will modify the Product Entity adding this field.











### Create the Entity Relations and Fields

First enable the module. After that:

1. Create the Fields with the UI.
2. Create the Entity Relations with the UI.
3. Create a directory inside your custom module: */modules/custom/customentity/config*
3. Export the configuration files that you created with the UI from */admin/config/development/configuration/full/export* to your directory created in the last step.

You should have the following files in your */modules/custom/customentity/config* directory:
```
# Form Displays
core.entity_form_display.color.color.default.yml
core.entity_form_display.colorstructure.colorstructure.default.yml
core.entity_form_display.product.product.default.yml
# Manage Displays
core.entity_view_display.color.color.default.yml
core.entity_view_display.colorstructure.colorstructure.default.yml
core.entity_view_display.product.product.default.yml
# Fields
field.field.color.color.field_color_structure.yml
field.field.color.color.field_value.yml
field.field.colorstructure.colorstructure.field_value.yml
field.field.product.product.field_color.yml
# Field Storage
field.storage.color.field_color_structure.yml
field.storage.color.field_value.yml
field.storage.colorstructure.field_value.yml
field.storage.product.field_color.yml
```










### How to Install this module

1. Install a new Drupal Instance

```
lando drupal site:install standard --langcode="en" --db-type="mysql" --db-host="database" --db-name="drupal8" --db-user="drupal8" --db-pass="drupal8" --db-port="3306" --site-name="d8" --site-mail="admin@example.com" --account-name="admin" --account-mail="admin@example.com" --account-pass="admin" --learning --uri="http://default" --no-interaction --force
```

1. Enable the module

```
lando drupal module:install customentity
```

2. Once enabled import the yml files with drupal console or the UI (the order of these commands matter)

##### Extra Field of Color Structure

```
lando drupal config:import:single  \
--file="field.storage.colorstructure.field_value.yml" \
--directory="/app/web/modules/custom/customentity/config"

lando drupal config:import:single  \
--file="field.field.colorstructure.colorstructure.field_value.yml" \
--directory="/app/web/modules/custom/customentity/config"


```

##### Extra Field of Color Entity

```

lando drupal config:import:single  \
--file="field.storage.color.field_value.yml" \
--directory="/app/web/modules/custom/customentity/config"

lando drupal config:import:single  \
--file="field.field.color.color.field_value.yml" \
--directory="/app/web/modules/custom/customentity/config"

```

### Entity Relation from Color to Color Structure

```
lando drupal config:import:single  \
--file="field.storage.color.field_color_structure.yml" \
--directory="/app/web/modules/custom/customentity/config"

lando drupal config:import:single  \
--file="field.field.color.color.field_color_structure.yml" \
--directory="/app/web/modules/custom/customentity/config"
```

### Entity Relation from Product to Color

```
lando drupal config:import:single  \
--file="field.storage.product.field_color.yml" \
--directory="/app/web/modules/custom/customentity/config"

lando drupal config:import:single  \
--file="field.field.product.product.field_color.yml" \
--directory="/app/web/modules/custom/customentity/config"
```

### Form Displays

```
lando drupal config:import:single  \
--file="core.entity_form_display.color.color.default.yml" \
--directory="/app/web/modules/custom/customentity/config"

lando drupal config:import:single  \
--file="core.entity_form_display.colorstructure.colorstructure.default.yml" \
--directory="/app/web/modules/custom/customentity/config"

lando drupal config:import:single  \
--file="core.entity_form_display.product.product.default.yml" \
--directory="/app/web/modules/custom/customentity/config"
```

### View Displays
```
lando drupal config:import:single  \
--file="core.entity_view_display.product.product.default.yml" \
--directory="/app/web/modules/custom/customentity/config"

lando drupal config:import:single  \
--file="core.entity_view_display.colorstructure.colorstructure.default.yml" \
--directory="/app/web/modules/custom/customentity/config"

lando drupal config:import:single  \
--file="core.entity_view_display.color.color.default.yml" \
--directory="/app/web/modules/custom/customentity/config"
```

Once enabled do not forget to clear the caches

```
lando drupal cr all
```


# Example 2: Using the content_entity_example

If you are not willing to use the Drupal Console you can do this exercise using the content_entity_example from drupal.og

### Creating the 1st Content Entity using the examples module

First Steps:

1. Open the content_entity_example from the examples module
1. Install & Uninstall content_entity_example
2. Rename 'Contact' and 'contact' to your Entity Type name
3. Rename 'Contact' on the *examples.module*
1. Install & Uninstall content_entity_example

Now do some changes

1. Change the Annotation for label in the EntityName class

### Creating the 2nd Content Entity using a relation to the 1st one

First Steps:

1. Duplicate the EntityName* files
2. Define new configurations for your Entity in the *yml files
3. Remove / Add Fields needed

Define the Entity Relations to the 1st Content Entity as a field

---

# Useful Links

Nice tutorials:
https://www.agoradesign.at/blog/how-create-custom-entities-bundle-support-drupal-8  
https://docs.acquia.com/article/lesson-41-entities-content-entities-and-configuration-entities 
https://docs.acquia.com/articles/drupal-8-fields-entities  
https://wunder.io/blog/configuration-entities-in-drupal-8/2014-07-14  
https://www.drupal.org/node/1809494  
https://www.drupal.org/docs/8/api/entity-api/creating-a-content-entity-type-in-drupal-8 
https://www.drupal.org/docs/8/api/entity-api/introduction-to-entity-api-in-drupal-8   

About bundles:  
https://www.drupal.org/node/2143499  
