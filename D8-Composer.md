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

Do have handy the git tipps
https://github.com/pierregermain/MyTux/wiki/git

https://www.drupal.org/docs/8/update/update-modules

Get the latest files and code from PROD

```
composer outdated "drupal/*"
composer update
drush updb
drush cr
drush cex
```

## To update core

https://www.drupal.org/docs/8/update/update-core-via-composer


# Notes about Update Drupal core 8.7 to 8.8

https://www.drupal.org/project/drupal/issues/3100173#comment-13388195  
https://www.palantir.net/blog/guide-drupal-8-8-update  
https://www.drupal.org/docs/develop/using-composer/using-drupals-composer-scaffold  

Ojo si no estas usando una distro de drupal correcta (mirar comentario #2 y #3)
https://www.drupal.org/project/drupal/issues/3049055

```
rm -rf composer.lock; rm -rf vendor/; rm -rf modules/contrib/; rm -rf core
composer require --update-with-dependencies drupal/core:^8.8
```

## Manual para hacer el updte desde 8.7 a 8.8

Esto es en el caso de haber tenido un proyecto en 8.7 sin el drupal/core-recommended

1. Instala Drupal con composer la versión que quieras:
    Comando sacado de: https://www.drupal.org/docs/develop/using-composer/using-composer-to-install-drupal-and-manage-dependencies

    Corre dicho comando en una nueva carpeta y crea un nuevo virtualhost

    ```
    composer create-project drupal/recommended-project drupal-8.8
    ```

    Instala la DB de Drupal con la UI: usa una DB nueva por ahora

2. Inicializa el proyecto con git hacia una nueva rama

```
git init
git add --all
git commit -m "Install drupal 8.8"
git remote add origin <url-del-proyecto>
git remote -v
git checkout -b drupal8_8
git push origin drupal8_8 
```

3. Haz backup de la db

4. Haz `composer require` de TODOS los módulos y themes usados
5. Copia módulos custom hacia el nuevo proyecto
6. Copia themes custom hacia el nuevo proyecto
7. Copia files al nuevo proyecto
8. Crea y configura carpeta de configuraciones
8. Configura el settings para que use la DB antigua
9. drush cr
10. chmod u+w sites/default
10. drush updb
11. Testing
12. Activar módulos que se tuvieron que desactivar para el update

# Pro Tipps

If something fails do one of the following:
 - have a look at your composer.json file
   - *Maybe core is in "replace" so it is defined as a polyfill and won't update*
 - delete vendor folders

# Composer templates

https://github.com/drupal/legacy-project  
https://github.com/drupal/recommended-project

