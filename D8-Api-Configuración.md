# Variables de estado (State API)

Son cambiantes en el tiempo, no pueden resetear y no afectan al funcionamiento de drupal.

Ejemplos:
 - Última ejecución del cron (variable system.cron_last)
 - Modo de mantenimiento (variable system.maintenance_mode)

Se pueden ver desde:
 - /devel/state
 - usando drupal console con `drupal dst`

## Obtener variables de estado

```
$val = \Drupal::state()->get('key');
$val = \Drupal::state()->get('key', 'default');

// Obtener varias variables a la vez
$keys = ['system.maintenance_mode', 'system.cron_last'];
$pairs = \Drupal::state()->getMultiple($keys);
```

## Guardar variables de estado

```

\Drupal::state()->set('module.variable',123);

// Asignación múltiple
$keyvalues = [
  'module.variable1' => 123,
  'module.variable2' => 'foo',
];
\Drupal::state()->setMultiple($keyvalues);
```
## Borrado de variables de estado

```
\Drupal::state()->delete('module.variable');

// Borrar varias variables a la vez
$keys = ['module.variable1', 'module.variable2'];
\Drupal::state()->deleteMultiple($keys);
```

# Configuración simple

## Nomenclatura

```
módulo.subsistema.yml
```

## Cargar configuración (sólo lectura)

Ejemplo: Cargar la configuración relacionada con el fichero de configuración `system.date.yml`:
```
$config = new ImmutableConfig;
$config = \Drupal::config('system.date');
```

## Cargar configuración (escritura / lectura)

$config = \Drupal::service('config.factory')->getEditable('system.date');


