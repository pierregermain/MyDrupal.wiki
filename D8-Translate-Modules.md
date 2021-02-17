# Consideraciones

 - En drupal el idioma base es el inglés: Siempre escribir la interfaz en inglés y luego traducirlo (aunque no vayas a realizar un sitio multilingue)
 - https://www.drupal.org/developing/api/8/localization
 - módulos a ser habilitados del núcleo 
    - Language 
    - Interface Translation

## Función t()

 - t() sigue estando disponible, la utilizaremos únicamente cuando no exista una alternativa basada en POO (por ejemplo en hooks).
 - API: https://api.drupal.org/api/drupal/core!includes!bootstrap.inc/function/t/8
 - se recomienda el uso del método $this->t() cuando esté disponible en lugar de t()
 - El método t() es proporcionado por el Trait [StringTranslationTrait]( https://api.drupal.org/api/drupal/core!lib!Drupal!Core!StringTranslation!StringTranslationTrait.php/trait/StringTranslationTrait/8)

```
use Drupal\Core\StringTranslation\StringTranslationTrait;

class MyClass {
  use StringTranslationTrait;
  public function doSth() {
  // ...
  $string = $this->t('Something');
  // ...
  }
}
```

Paso de parámetros:

Ejemplo 1:

```
$this->t('The content has been viewed %count times', ['%count' => $count]);
```

Ejemplo 2:

```
$context['message'] = $this->t('Synchronizing configuration: @op @name in @collection.',
  [
    '@op' => $operation['op'],
    '@name' => $operation['name'],
    '@collection' => $operation['collection']
  ]);
```

### Tipos de variables de sustitución posibles:
 - @variable. La cadena será "limpiada" a código HTML
 - %variable. Devuelve el texto entre etiquetas <em></em>
 - :variable. Realiza más limpieza aún. Se usa cuando se sustituye una URL.

Más info en:

https://api.drupal.org/api/drupal/core!lib!Drupal!Component!Render!FormattableMarkup.php/function/FormattableMarkup::placeholderFormat/8
https://api.drupal.org/api/drupal/core!lib!Drupal!Component!Utility!Html.php/function/Html::escape/8
https://api.drupal.org/api/drupal/core!lib!Drupal!Component!Utility!UrlHelper.php/function/UrlHelper::stripDangerousProtocols/8

### Formateador plural

Si queremos usar el plural, en vez de usar $this->t() usaremos $this->formatPlural().

En código no POO usaremos:

```
\Drupal::translation()->formatPlural($statistics['totalcount'],
'1 view', '@count views');
```


# Ficheros de traducción

p.318

 - Formato: po y pot
 - Software: PoEdit



