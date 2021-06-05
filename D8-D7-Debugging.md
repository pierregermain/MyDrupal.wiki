# XDEBUG en Netbeans contra servidor remoto

Abrimos un túnel haciendo

```
sshpass -p your-password ssh -p2220 your-user@your-remote-host -R 9002:127.0.0.1:9002
```



# XDEBUG en Devilbox usando Phpstorm

Para configurar XDEBUG en PHPSTORM hay que ir comprobando pasito a paso cada opción de configuración.

## Desde Settings

 1. Desde *File > Settings > PHP* seleccionar
    - PHP 7.4
    - CLI Interpreter: (Antiguamente no hacía falta) Seleccionamos los siguiente:
      - Seleccionamos Add > From Docker Vagrant ...
          - Seleccionamos Docker (No docker compose)
              - Image Name: devilbox/php-fpm:7.4
              - Php Interpreter path: php
          - Se te rellenaran los datos de PHP Version y Xdebug Version

 2. Desde *File > Settings > PHP > Debug*
    - Seguir los 4 pasos. 
    - Al hacer el validation script usa los siguientes datos:
      - Path to script: /home/pierre/webapps/devilbox/data/www/drupal-9/web
      - Url: http://drupal-9.loc  
   Te dirá las cosas que te faltan. En mi caso me dice que debo usar "172.16.238.1" para la variable `xdebug.client_host` y/o `xdebug.remote_host` en el `php.ini` (de mi computadora local (host) que usará remotamente mi devilbox)
    - Por defecto usamos el puerto 9000 para XDEBUG 
 3. Desde *File > Settings > Language and Frameworks > PHP > Debug > DBGp Proxy* usar lo siguiente:
    - IDE KEY : PHPSTORM
    - Host: 0.0.0.0
    - Port: 9001
 4. Desde *File > Settings > Language and Frameworks > PHP > Servers * creamos un nuevo Server:
     - Host: 172.16.238.1
     - Port: 9000
     - Debugger: Xdebug
     - Relacionamos Path Mapping (esto es muy importante hacerlo bien):
         /home/pierre/webapps/devilbox/data/www/drupal-7/drupal-7.69 se relaciona con  
         /shared/httpd/drupal-7/www

## Desde Configuration Settings en el menú de xdebug: 

No hace falta crear ninguna configuración. Toma la de por defecto creada en el Settings general.

## Php.ini del devilbox (en la maquina local (Host))

En cuanto al php.ini he usado estos datos:
```
; I need a lot of memory
memory_limit = 4096M
; Uploads
; Note: "post_max_size" should be greater than "upload_max_filesize"
post_max_size           = 1000M
upload_max_filesize     = 900M
max_file_uploads        = 10

; Xdebug
xdebug.default_enable   = On
xdebug.profiler_enable  = On
xdebug.remote_enable    = On
xdebug.remote_autostart = On
xdebug.remote_handler   = dbgp
xdebug.remote_port      = 9000
xdebug.idekey           = PHPSTORM
xdebug.remote_log       = /var/log/php/xdebug.log
; The Linux way
xdebug.remote_host=172.168.238.1
xdebug.remote_connect_back=1

```

---

Mas info vieja en:

https://github.com/pierregermain/MyDrupal/wiki/IDE-INTEGRATION-with-VAGRANT

En la documentación de devilbox dicen que hay que hacer redirects usando ssh -i que a mi nunca me ha echo falta.
  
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