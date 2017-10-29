# D8 Creating Content Entity Relations

With the following module we can see our Content Entity Relations

https://www.drupal.org/project/erd

Maybe nice tuto

https://www.agoradesign.at/blog/how-create-custom-entities-bundle-support-drupal-8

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
2. Improve the public function buildRow(EntityInterface $entity) in the ListBuilder

# Creating the 2nd Content Entity using a relation to the 1st one

First Steps:

1. Duplicate the EntityName* files
2. Define new configurations for your Entity in the *yml files
3. Remove / Add Fields needed

Define the Entity Relation

(...)

# Example 2: Using the config_entity_example


