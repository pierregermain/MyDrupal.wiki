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

[Quick D10 quick start](https://ddev.readthedocs.io/en/latest/users/quickstart/#drupal)

When installing ddev with drupal, if you get 403 error have a look at your docroot configuration:

```
$cat .ddev/config.yaml 
(...)
docroot: web
(...)
```

Commands once installed

```
ddev drush uli
ddev start #to spin up the project.
ddev launch #to open your project in a browser.
ddev describe #to get project details
ddev help #to investigate commands.
ddev xdebug off|on
```

[More commands](https://ddev.readthedocs.io/en/latest/users/usage/cli/#lots-of-other-commands)
[Drupal specific information](https://ddev.readthedocs.io/en/latest/users/usage/cms-settings/#cms-specific-help-and-techniques)

## Backup & restore drupal db

    $ mysqldump -h mysql -p -u root drupal-8 > drupal-8-$(date +%Y-%m-%d-%H.%M).sql`  
    $ mysqldump -h mysql -p -u root drupal-9 > /shared/backups/d9/drupal-9-$(date +%Y-%m-%d-%H.%M).sql`

## My Devilbox

docker-compose.yml

```
+++ b/docker-compose.yml
@@ -108,6 +108,9 @@ services:
       - ./.env
 
     environment:
+      - XDEBUG_CONFIG=client_host=${MYIP}
+      - DEBUG=1
+
```


## Express Install Drupal 9 in Devilbox (drupal-9.loc)

Inside Devilbox
```
mkdir drupal-9
cd drupal-9
composer show drupal/recommended-project --all
composer create-project drupal/recommended-project .
# composer create-project drupal/recommended-project:9.5.7 . 
ln -s web/ www
# ln -s web/ htdocs
```
Inside your host, in /etc/hosts
```
127.0.0.1 drupal-9.loc
```
Now test http://drupal-9.loc

Inside devilbox install db and drupal
```
mysql -h mysql -u root -p  -e 'DROP DATABASE `drupal-9`' ; 
mysql -h mysql -u root -p  -e 'CREATE DATABASE `drupal-9`' ;
# Creating a new drupal site 
drush8 si standard --db-url=mysql://root:@mysql/drupal-9
# Importing existing site
mysql -h mysql -p -u root drupal-9 < /shared/backups/drupal-9.sql
```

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