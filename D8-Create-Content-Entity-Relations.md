# D8 Creating Content Entity Relations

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

# Example 0: Using Drupal Console (under lando)

Steps:
1. Create the Module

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

Yml representation:
```
commands:
  - command: 'generate:module'       
    options:                         
        module: customentity         
        machine-name: customentity   
        module-path: /modules/custom 
        description: 'Custom Entity' 
        core: 8.x                    
        package: Custom              
        module-file: true            
        composer: true               
        test: true                   
        twigtemplate: true           
        learning: true               
        uri: 'http://default'

```

2. Create the Product Class

```
$ drupal generate:entity:content  \
--module="customentity" \
--entity-class="Product" \
--entity-name="product" \
--base-path="/admin/structure" \
--label="Product" \
--is-translatable \
--revisionable \
--learning \
--uri="http://default" \
--no-interaction

```

Yml Representation

```
commands:
  - command: 'generate:entity:content' 
    options:                           
        module: customentity           
        entity-class: Product          
        entity-name: product           
        base-path: /admin/structure    
        label: Product                 
        is-translatable: true          
        revisionable: true             
        learning: true                 
        uri: 'http://default'
```
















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


