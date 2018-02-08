# MyDrupal Wiki

## Lando

Steps:

1. Get Composer. Make it global.
1. Get docker with this script: https://get.docker.com/
1. [Install Lando](https://docs.devwithlando.io/tutorials/drupal8.html#)

### Optional

[Edit Proxy](https://docs.devwithlando.io/config/proxy.html)

Create in *~/.lando* the file *config.yml*

```
proxy: ON
proxyDomain: lndo.site
#proxyHttpPort: 80
proxyHttpPort: 88
#proxyHttpsPort: 443
proxyHttpsPort: 444
proxyDash: 58086
proxyHttpFallbacks:
  - 8000
  - 8080
  - 8888
  - 8008
proxyHttpsFallbacks:
  - 444
  - 4433
  - 4444
  - 4443
```

## Installation of D8

Create lando folder
```
cd ~
mkdir lando
cd lando
```

Get drupal folder from lando examples
```
git clone https://github.com/lando/lando
cp -r lando/examples/drupal8 ./drupal8
cd drupal8
```

Edit and start lando
``` 
vim .lando.yml
lando composer install
lando composer update
#if autoload not present: lando composer drupal-scaffold
lando start
lando
```

Nice commands
```
# Get DB connection info
lando info

# Run drush commands
cd web
lando drush status

# Run console commands
cd web
lando drupal
```


## & useful commands

```
lando poweroff
lando start
lando drupal init
lando info
lando drupal site:install
```

```

lando drupal site:install standard \
--langcode="en" --db-type="mysql" \
--db-host="database" --db-name="drupal8" --db-user="drupal8" \
--db-pass="drupal8" --db-port="3306" \
--site-name="d8" --site-mail="admin@example.com" \
--account-name="admin" --account-mail="admin@example.com" --account-pass="admin" \
--learning --uri="http://default" --no-interaction --force \

```
Now visit

http://d8.lndo.site:88

# Kalabox Wiki

https://github.com/pierregermain/MyDrupal/wiki/Kalabox
