# Watchdog

 - En D7 se usaba watchdog(), ahora en D8 usamos el servicio 'logger.factory'.

```
\Drupal::logger($channel)->log($level, $message, $context)
```

donde:
 - $channel generalmente se corresponde con nuestro módulo.

Otros métodos disponibles en LoggerInterface: https://api.drupal.org/api/drupal/vendor!psr!log!Psr!Log!LoggerInterface.php/interface/LoggerInterface/8

 - emergency($message, $context)
 - alert($message, $context)
 - critical($message, $context)
 - error($message, $context)
 - warning($message, $context)
 - notice($message, $context)
 - info($message, $context)
 - debug($message, $context)


Ejemplo:
```
\Drupal::logger('my_module')->notice(t('New User %username inserted.'),
[
'%username' => $form_state->getValue('username'),
]);
```




# Messenger

```
\Drupal::messenger()->addStatus(t('This is a successful message.'));
\Drupal::messenger()->addWarning(t('This is a warning message.'));
\Drupal::messenger()->addError(t('This is an error message.'));
```

