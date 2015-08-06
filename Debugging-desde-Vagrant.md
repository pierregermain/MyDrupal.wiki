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

 - Php Remote Debug
 - añadir server (con dominio, no ip)

