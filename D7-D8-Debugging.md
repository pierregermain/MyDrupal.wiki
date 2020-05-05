

# Phpstorm

Ir comprobando cada opción desde el settings general:
 - Hacer el validation script. Te dirá las cosas que te faltan. En mi caso me dice que debo usar "172.16.238.1" para la variable xdebug.remote_host
 - 


 y luego crear una configuración

xdebug	phpstorm dbgproxy

```
Idekey: PHPSTORM, 
Host: 0.0.0.0, 
Port: 9000
```

xdebug	phpstorm debug port	9000


xdebug phpstorm server
```	
URL drupal-7.loc, 
Port 80, 
Use path mapping 
./data/www/drupal-7 ==> /shared/httpd/drupal-7

xdebug	php.ini (./cfg/php-ini-7.2/php.ini)
```
; idekey value is specific to PhpStorm
xdebug.idekey=PHPSTORM

; Defaults
xdebug.default_enable=1
xdebug.remote_enable=1
xdebug.remote_port=9000

; The Linux way
xdebug.remote_connect_back=1

; Optional: Set to true to always auto-start xdebug
xdebug.remote_autostart=false
```

Mas info vieja en:

https://github.com/pierregermain/MyDrupal/wiki/IDE-INTEGRATION-with-VAGRANT
  
---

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