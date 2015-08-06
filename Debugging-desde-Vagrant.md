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

## Desde PHPStorm

1. Edit configurations (Icono Play)

 - Seleccionar View > Toolbar para ver el Toolbar
 - Ahora si, podemos ir a preferencias, una vez dentro buscar "server"
   - añadir server (con IP y puerto)
   - use path mapping:
      - usar absolute path para el path absolute de vagrant

2. Meter un breakpoint en el IDE.

3. Darle a "listen"

