## Get Composer

1. Install composer

    https://getcomposer.org/download/

  - It's important to put composer in a `bin` folder
  - It's important to be able to execute composer using `composer` instead of `composer.phar`

2. Install drupal

    To install drupal in `~/webapps/some-dir` we do

    ```
    cd webapps;
    composer create-project drupal-composer/drupal-project:8.x-dev some-dir --stability dev --no-interaction
    ```

    **Have a look if you need to `sudo apt-get install` some dependencies. And do not forget to restart the service `apache2`**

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

# Updating

https://www.drupal.org/docs/8/update/update-modules

## Update modules (not being core) to recommended minor version

I just use composer require without options.

composer require 'drupal/admin_toolbar:^2.2';
composer require 'drupal/ctools:^3.4';
composer require 'drupal/fullcalendar_view:^2.6';
composer require 'drupal/pathauto:^1.8';
composer require 'drupal/redirect:^1.5';
composer require 'drupal/token:^1.7';
composer require 'drupal/typed_data:^1.0';


1. Put site in maintenance 
 - Get Files 
 - Git pull your code
1. Listing of outdated modules
 - composer outdated "drupal/*"

## To update core

https://www.drupal.org/docs/8/update/update-core-via-composer






2. Update drupal core





