# Envío de emails

## hook_mail()

 - https://api.drupal.org/api/drupal/core!core.api.php/function/hook_mail/8
 - Ahí se definen las plantillas.
 - Se define dentro del *.module

```
hook_mail ($key, &$message, $params)

 donde:
   $key Cadena de texto que servirá para identificar al email, ya que una misma función hook_mail() puede implementar varios emails.
   $message, array con los siguientes elementos:
     id
     to
     subject
     body
     from
```






## plugin Mail Manager

Es el que envía el email y rellena variables / datos (por ejemplo el destinatario)

 - servicio 'plugin.manager.mail'

```
MailManager::mail($module, $key, $to, $langcode, $params = array(), $reply =
NULL, $send = TRUE)
```

se puede meter en un submit por ejemplo

## Función hook_mail_alter()

```
/**
* Implements hook_mail_alter().
*/
function mymodule_mail_alter(&$message) {
if($message['id'] == 'contact_page_mail'){
$site_name = \Drupal::config('system.site')->get('name');
$signature = t("\n--\nMail altered by email_example module.",
array(), $options);
$message['body'][] = t("Mail sent out from @site-name",
array('@site-name' => $site_name));
}
}
```







