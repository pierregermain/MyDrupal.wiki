Pasos:

## Desde Vagrant

1. Instalar Xdebug

  ```
  apt-get install php5-xdebug
  ```

2. Ver donde esta el php.ini

  ```
<?php
phpinfo();
?>
  ```

3. Modificar fichero ini. Debe aparecer al final del mismo lo siguiente:

  ```
;;;;;;;;;;;;;;;;;;;;;;;;;;
; Added to enable Xdebug ;
;;;;;;;;;;;;;;;;;;;;;;;;;;
; use the following command to find xdebug.so:
; find / -name 'xdebug.so' 2> /dev/null
zend_extension="/usr/lib/php5/20090626/xdebug.so"
xdebug.default_enable = 1
xdebug.remote_enable = 1
xdebug.remote_handler=dbgp
xdebug.remote_host=33.33.33.1;sería nuestro local
xdebug.remote_port = 9000
xdebug.remote_autostart = 1
xdebug.idekey = "vagrant"
xdebug.remote_connect_back = 1
xdebug.remote_log="/var/log/xdebug/xdebug.log"
  ```

4. Reinciar Php. Si no sabemos hacerlo simplemente ...
  4. vagrant provision
  5. vagrant halt
  6. vagrant up

## Configuración de PHPStorm

1. Seleccionar *View > Toolbar* para ver el Toolbar
 - Ahora si, podemos ir a preferencias, una vez dentro buscar **server**
   - añadir server (con IP y puerto)
   - darle a *use path mapping*
      - añadir el absolute path para el path absolute de vagrant

2. Meter un breakpoint por ejemplo en el theme desde el IDE.

3. Darle al botón *listen* desde el IDE.

4. Recargar la página correspondiente al theme donde este el breakpoint.

## Configuración de Aptana

- Primero ver si los siguientes ficheros se abren con el *Internat PHP Editor*
  - *.module
  - *.install
  - *.theme

- Si no funciona el autocomplete:
  Bajar y Extraer Drupal en alguna ruta
  Window->Preferences->Aptana Studio->Editors->PHP->Libraries seleccionar"New user library". Meter el Drupal extraído.

- Drupal API

http://knackforge.com/blog/vannia/setting-aptana-studio-3-ide-drupal-development

- Ruble Drupal-Bundle-for-Aptana:

Hay dos formas de instalarlo. Esta es la forma manual:

  ```
cd Documents/Aptana\ Rubles/
git clone clone git@github.com:HollyIT/Drupal-Bundle-for-Aptana.git
  ```

