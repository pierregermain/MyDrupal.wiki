- [Watchdog](#watchdog)
	- [tldr](#tldr)
- [Messenger](#messenger)
	- [tldr](#tldr-1)
- [Inyección del logger](#inyección-del-logger)
- [Implementar un sistema de log personalizado](#implementar-un-sistema-de-log-personalizado)

# Watchdog

## tldr

```
\Drupal::logger('my_module')->notice(t('New User %username inserted.'),
[
'%username' => $form_state->getValue('username'),
]);
```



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


Concretamente el método log acepta también el parámetro #level que puede ser RfcLogLevel::NOTICE, RfcLogLevel::ALERT, RfcLogLevel::EMERGENCY, etc.)



Ejemplo con log
```
// Ejemplo log()
\Drupal::logger('php')->log($error['severity_level'], '%type:
@message in %function (line %line of %file) @backtrace_string.',
$error);
```

# Messenger

## tldr

```
\Drupal::messenger()->addStatus(t('This is a successful message.'));
\Drupal::messenger()->addWarning(t('This is a warning message.'));
\Drupal::messenger()->addError(t('This is an error message.'));
```

# Inyección del logger

Ejemplo: /core/modules/image/scr/ImageEffectBase.php

```
use Psr\Log\LoggerInterface;

//...

  /**
   * A logger instance.
   *
   * @var \Psr\Log\LoggerInterface
   */
  protected $logger;

/...

  /**
   * {@inheritdoc}
   */
  public function __construct(array $configuration, $plugin_id, $plugin_definition, LoggerInterface $logger) {
    parent::__construct($configuration, $plugin_id, $plugin_definition);

    $this->setConfiguration($configuration);
    $this->logger = $logger;
  }

  /**
   * {@inheritdoc}
   */
  public static function create(ContainerInterface $container, array $configuration, $plugin_id, $plugin_definition) {
    return new static(
      $configuration,
      $plugin_id,
      $plugin_definition,
      $container->get('logger.factory')->get('image')
    );
  }
///...

$this->logger->notice('...');

//....
$container->get('logger.factory')->get('image')
```

# Implementar un sistema de log personalizado

para no escribir en la tabla watchdog


services

```
services:
  logger.mymodule:
    class: Drupal\mymodule\Logger\MymoduleLog
    tags:
      - { name: logger }
```

clase /src/Logger/MymoduleLoggerLog
```
<?php

namespace Drupal\mymodule\Logger;

use Drupal\Core\Logger\RfcLoggerTrait;
use Psr\Log\LoggerInterface;

class MymoduleLog implements LoggerInterface {

  use RfcLoggerTrait;

  /**
   * {@inheritdoc}
   */
  public function log($level, $message, array $context = []) {
    // Custom log
  }

}
```

Para usar el servicio una vez inyectado

```
$this->logger->notice('Test message');
```


Para usar el servicio sin DI:
```
  \Drupal::service('logger.mymodule')->log(RfcLogLevel::NOTICE,"hello");
```

Más info sobre servicios y DI:
https://github.com/pierregermain/MyDrupal/wiki/D8-Inyecci%C3%B3n-de-servicios-en-la-clase-controladora-(current-user)

Otro ejemplo completo:
/core/modules/dblog/src/Logger/DbLog.php
 - Uso del RfcLoggerTrait
   - Sólo necesitas implementar el método Log()