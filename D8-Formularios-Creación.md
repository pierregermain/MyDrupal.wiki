# Links Importantes:

 - [Form Api](https://api.drupal.org/api/drupal/core!core.api.php/group/form_api/8)
 - [Introduction](https://www.drupal.org/node/2117411)
 - [Form Api Example from examples module](https://api.drupal.org/api/examples/form_api_example%21form_api_example.module/group/form_api_example/8.x-1.x)


# Formulario básico

Pasos:

**1. Crear el fichero routing**

```
my_module.simple:
  path: '/my-route/forms/simple'
  defaults:
    _form: '\Drupal\my_module\Form\Simple'
    _title: 'Simple Form'
  requirements:
    _permission: 'access content'
```

**2. Creación de la clase, nombre debe coincidir con el nombre de la clase**
`/src/Form/Simple.php`

Extendemos de [FormBase](https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Form!FormBase.php/class/FormBase/8)

Consideraciones:
 - $form contiene la estructura por defecto del formulario.
 - $form_state de tipo FormStateInterface contiene los valores de los campos enviados por el usuario o almacenados.
 - getFormId() sirve para dar un ID único a nuestro formulario para poder modificarlo desde otros módulos con hook_form_alter().
 - finalmente definimos validateForm() y submitForm().


```(php)
<?php

namespace Drupal\my_module\Form;

use Drupal\Core\Form\FormBase;
use Drupal\Core\Form\FormStateInterface;

/**
 * Implements the Simple form controller.
 *
 * @see \Drupal\Core\Form\FormBase
 */
class Simple extends FormBase {

  public function buildForm(array $form, FormStateInterface $form_state) {
    //.. Definir estructura
    return $form;
  }

  public function getFormId() {
    return 'my_module_simple';
  }

  public function validateForm(array &$form, FormStateInterface $form_state) {
  }

  public function submitForm(array &$form, FormStateInterface $form_state) {
  }

}
```

**3. Definimos la estructura del formulario desde el buildForm():**

```
    $form['title'] = [
      '#type' => 'textfield',
      '#title' => $this->t('Title'),
      '#description' => $this->t('The title must be at least 5 characters long.'),
      '#required' => TRUE,
    ];
```


