# Visual Studio y XDEBUG

 - Requisitos: 
   - Tener la extensión de xdebug de PHP instalada / habilitada
   - Instalar *felixfbecker.php-debug* extension

 - Ver configuración de PHP en http://drupal-7.loc/admin/reports/status/php
 - Meterle un ` echo "hola";die();` al principio de tu `index.php` para ver que entra en tu código.
 - Tienes que meterle un PHP DEGUG configuration file a tu visual studio. Si por error metes uno para node js tienes que borrarlo desde el sistema de ficheros (en la carpeta `.vscode`)
 - Ahora si: Puedes agregar un breakpoint a tu código.
 


 - Misc:
    - Si no te va hay un wizard (copias y pegas el output del php info) y te dice lo que te falta
 - Info en devilbox https://devilbox.readthedocs.io/en/latest/intermediate/configure-php-xdebug/toolbox/vscode.html#configure-php-xdebug-toolbox-vscode

# Phpstorm

https://github.com/pierregermain/MyDrupal/wiki/IDE-INTEGRATION-with-VAGRANT
  


---

# Debug themes

https://www.drupal.org/docs/7/theming/overriding-themable-output/working-with-template-suggestions

# Debuggear el instalador de un módulo.

Es práctico usar mensajes del tipo:
```
  drush_log('Valor Variable: '.$variable, 'warning');
```

Instalar e desinstalar de la siguiente forma el módulo:
```
clear;drush cc all; drush en -y NOMBRE_MODULO;drush cc all;
clear;drush cc all; drush pm-disable -y NOMBRE_MODULO;drush pm-uninstall -y NOMBRE_MODULO;
```