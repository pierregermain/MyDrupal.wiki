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

3. Modificar fichero ini. Debe aparecer los siguiente:

  ```
xdebug.remote_enable = 1
xdebug.remote_connect_back = 1
xdebug.remote_autostart = 1
xdebug.idekey = "vagrant"
  ```

4. Reiniciar php desde vagrant

## Desde PHPStorm

1. Edit configurations (Icono Play)

 - Seleccionar View > Toolbar para ver el Toolbar
 - Ahora si, podemos ir a preferencias, una vez dentro buscar "server"
   - añadir server (con dominio, no ip)
   - use path mapping:
      - usar absolute path para el path absolute de vagrant

2. Meter un breakpoint en el IDE.

3. Darle a "listen"

