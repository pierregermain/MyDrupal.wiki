## Get Composer

1. Install composer

 https://getcomposer.org/download/

  - Es importante meterlo en `bin`
  - Es importante poder ejecutar composer haciendo `composer` en vez de composer.phar

2. Instalar drupal

Para instalar en `~/webapps/some-dir` hacemos

```
cd webapps;
composer create-project drupal-composer/drupal-project:8.x-dev some-dir --stability dev --no-interaction
```

## To install new module

```
composer require vendor/package:<package-version>
```

Ex. `composer require drupal/juicerio:1.x-dev`

## To disable module

```
composer remove vender/package
```

## To enable/disable modules

```
composer install
```

## To update core

https://www.drupal.org/docs/8/update/update-core-via-composer

