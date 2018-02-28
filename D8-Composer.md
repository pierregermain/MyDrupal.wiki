Información sobre composer:

https://github.com/pierregermain/MyPHP/wiki/Composer

# Pasos

1. Instalar composer

  Ver https://getcomposer.org/download/

  - Es importante meterlo en `bin`
  - Es importante poder ejecutar composer haciendo `composer` en vez de composer.phar

2. Instalar drupal

  Para instalar en `~/webapps/some-dir` hacemos

  ```
cd webapps;
composer create-project drupal-composer/drupal-project:8.x-dev some-dir --stability dev --no-interaction
```
3. Instalar drupal console con drupal-composer

  Ver https://github.com/hechoendrupal/drupal-console#download-using-drupalcomposer

4. Instalar instancia de drupal

```
cd webapps;
cd drupal8dev
drupal site:install
```



