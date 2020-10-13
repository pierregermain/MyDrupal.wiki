# Crear un Submit y Validate Form customizado

```(php)

<?php

/*
 * Implements hook_form_alter
 */

use Drupal\Core\Form\FormStateInterface;
use Symfony\Components\HttpFoundation\Request;

function mymodule_form_alter(&$form, FormStateInterface $form_state, $form_id) {

// TODO usar ENTITY_form_alter

  if ($form_id == 'node_nombre-del-ct_form' || 
      $form_id == 'node_nombre-del-ct_edit_form') {
  
    // custom validate
    $form['#validate'][] = 'mymodule_validate_form';
     
    // custom submit
    // https://www.drupal.org/node/2637958
    foreach (array_keys($form['actions']) as $action) {
      if ($action != 'preview' && isset($form['actions'][$action]['#type']) && $form['actions'][$action]['#type'] === 'submit') {
        $form['actions'][$action]['#submit'][] = 'mymodule_node_submit_form';
      }
    }


  }

}

// Submit Form
function mymodule_node_submit_form($form, FormStateInterface &$form_state) {

  if ($form['#attributes']['class'][0] == 'node-nombre-del-ct-edit-form' ||
      $form['#attributes']['class'][0] == 'node-nombre-del-ct-form') {
  
(...)
  
  }

}

// Validate Form
function mymodule_validate_form(&$form, FormStateInterface &$form_state) {

  if ($form['#attributes']['class'][0] == 'node-nombre-ct-edit-form' ||
      $form['#attributes']['class'][0] == 'node-nombre-ct-form') {
  
(...)
 
  }

}

```
