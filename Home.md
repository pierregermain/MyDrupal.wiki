# MyDrupal Wiki

## Must Have Wikis

 - [Routes and Menus](https://github.com/pierregermain/MyDrupal/wiki/D8-Routes,-Menus,-Tasks,-Links-and-URL's)
 - [Api Configuration](https://github.com/pierregermain/MyDrupal/wiki/D8-Api-Configuraci%C3%B3n)
 - [Config Split](https://github.com/pierregermain/MyDrupal/wiki/D8-Config-Split)
 - [DB](https://github.com/pierregermain/MyDrupal/wiki/D8-DB-Database)
 - [DB Messenger Logger](https://github.com/pierregermain/MyDrupal/wiki/D8-Messenger-Logger-Watchdog)
 - [Forms](https://github.com/pierregermain/MyDrupal/wiki/D8-Formularios---Creaci%C3%B3n)
 - [Plugins](https://github.com/pierregermain/MyDrupal/wiki/D8-Plugins)
 - [Plugins Creation](https://github.com/pierregermain/MyDrupal/wiki/D8-Plugins-Creaci%C3%B3n)
 - [Services DI](https://github.com/pierregermain/MyDrupal/wiki/D8-Inyecci%C3%B3n-de-servicios-en-la-clase-controladora-(current-user))
 - [Services Creation](https://github.com/pierregermain/MyDrupal/wiki/D8-Services-Creation)
 - [Users and Roles](https://github.com/pierregermain/MyDrupal/wiki/D8-Usuarios-(Users)-y-Roles)
 - [Theming Themes](https://github.com/pierregermain/MyDrupal/wiki/D8-Theming-Themes)
 - [Theming Modules](https://github.com/pierregermain/MyDrupal/wiki/D8-Theming-Modules)
 - [Entity API - Operaciones CRUD - Entidades de configuración](https://github.com/pierregermain/MyDrupal/wiki/D8-Entity-API)
 - [Entity API - Entidades de contenido](https://github.com/pierregermain/MyDrupal/wiki/D8-Entity-API-Entidades-de-contenido)
 - [Text Formats and Filters](https://github.com/pierregermain/MyDrupal/wiki/D8-Formatos-de-texto-y-Filtros)
 - [Files and Images](https://github.com/pierregermain/MyDrupal/wiki/D8-Ficheros-(Files)-e-im%C3%A1genes)
 - [Sistema de Búsqueda (Search)](https://github.com/pierregermain/MyDrupal/wiki/D8-Sistema-de-B%C3%BAsqueda-(Search))
 - [Translate modules](https://github.com/pierregermain/MyDrupal/wiki/D8-Translate-Modules)
 - [Updating Drupal](https://github.com/pierregermain/MyDrupal/wiki/D8-Updating-drupal)
 - [Automatic Tests](https://github.com/pierregermain/MyDrupal/wiki/D8-Automatic-Tests)
 - [Emails](https://github.com/pierregermain/MyDrupal/wiki/D8-Emails)
 - [Logs](https://github.com/pierregermain/MyDrupal/wiki/D8-Messenger-Logger-Watchdog)
 - [Views](https://github.com/pierregermain/MyDrupal/wiki/D8-Views)

## ddev

[Quick D11 quick start]

When installing ddev with drupal, if you get 403 error have a look at your docroot configuration:

```
brew update && brew upgrade ddev/ddev/ddev
mkdir my-project && cd my-project
ddev config --project-type=drupal11 --docroot=web --create-docroot
ddev composer create-project drupal/cms
ddev add-on get ddev/ddev-adminer
```

Commands once installed
```
ddev drush uli
ddev start #to spin up the project.
ddev launch #to open your project in a browser.
ddev describe #to get project details
ddev help #to investigate commands.
ddev xdebug off|on
ddev snapshot #backup db
ddev stop
```

[More commands](https://ddev.readthedocs.io/en/latest/users/usage/cli/#lots-of-other-commands)
[Drupal specific information](https://ddev.readthedocs.io/en/latest/users/usage/cms-settings/#cms-specific-help-and-techniques)


## Attempting to re-run cron while it is already running.

```
DELETE FROM semaphore WHERE name='cron'
```
## Examples

https://git.drupalcode.org/project/examples

## Cache

- [Disable Drupal 8 caching during development](https://www.drupal.org/node/2598914)
- [Enable Drupal 8 caching during development](https://www.dx-experts.nl/blog/2017/drupal-8-development-caching)

# Sniff code

## Using drupal/coder

 - https://www.drupal.org/node/1419988

```
# 1. Install coder
composer global require drupal/coder

# 2. Check the installed location (needed in next step)
composer global show -P
We assume route "~/.composer/vendor/drupal/coder"

# 3. Add this to your .bashrc (to make `phpcs` and `phpcbf` available)
export PATH="$PATH:$HOME/.composer/vendor/bin"

# 4. Register the Drupal and DrupalPractice Standards
composer global require drupal/coder:^8.3.1
composer global require dealerdirect/phpcodesniffer-composer-installer
phpcs  --config-set installed_paths ~/.composer/vendor/drupal/coder/coder_sniffer
phpcbf --config-set installed_paths <path-to-code_sniffer>

# 5. Verify
phpcs -i
phpcbf -i

# 6. Have fun
cd /var/html/www/
phpcs --standard=Drupal,DrupalPractice <path-to-module>
# To Fix Errors automatically
phpcbf --standard=Drupal,DrupalPractice <path-to-module>
```

## From IDE
 - Code sniffer with coder from Drupal.org 
 - https://www.jetbrains.com/help/phpstorm/using-php-code-sniffer.html

## Quickly

``` docker run -it --rm -v "%cd%":/app -w /app hussainweb/drupal-code-quality:latest phpcs --standard=Drupal,DrupalPractice,DrupalSecure --extensions=php,module,inc,install,test,profile,theme ```


on your directory you want to check with code sniffer I have Drupal,DrupalPractice

https://github.com/hussainweb/drupal-code-quality/blob/master/README.md

## Drupal Check

https://glamanate.com/blog/proper-introduction-drupal-check?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_388_05_16_2019

## Config - Unable to uninstall

https://karthikeyanmanivasagam.wordpress.com/2018/02/12/unable-to-install-already-exist-in-active-configuration-drupal-8/

## Tests

```
vim ./core/phpunit.xml.dist
./vendor/bin/phpunit -c ./core/phpunit.xml.dist ./modules/custom/
```

# Search through a whole database in Drupal? 
(thanks to @juampynr)
```
drush sql-dump --ordered-dump > dump.sql
egrep -rn 'some regex' dump.sql | cut -c1-100
```