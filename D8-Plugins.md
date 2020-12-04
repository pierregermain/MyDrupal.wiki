# Sobre Plugins

 - [Plugin Api overview](https://www.drupal.org/docs/8/api/plugin-api/plugin-api-overview)


# Plugin tipo Bloque

Más info en: [Block API](https://api.drupal.org/api/drupal/core!modules!block!block.api.php/group/block_api/8)

 - Se crean en /src/Plugin/Block
 - Extendemos de [BlockBase](https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Block!BlockBase.php/class/BlockBase/8) que implementa [BlockPluginInterface](https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Block!BlockPluginInterface.php/interface/BlockPluginInterface/8)
    - Obliga a usar la annotation `@Block`
    - Obliga a implementar el método build.

Ejemplo:

```
namespace Drupal\mymodule\Plugin\Block;

use Drupal\Core\Block\BlockBase;

/**
 * Provides a Simple example block.
 *
 * @Block(
 *
id = "mymodule_simple_block",
 *
admin_label = @Translation("Mymodule Simple Block")
 * )
 */
class SimpleBlock extends BlockBase {

  public function build() {
    return [
      '#markup' => '<span>' . $this->t('Sample block') . '</span>',
    ];
  }
}

```

## Formulario de configuración de bloques

 - Usamos el método [buildConfigurationForm](https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Block!BlockBase.php/function/BlockBase::buildConfigurationForm/8)

```
  public function defaultConfiguration() {
    return [
      'label' => 'Custom Title',
      'label_display' => FALSE,
    ];
  }
```

