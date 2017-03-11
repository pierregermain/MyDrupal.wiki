#MyDrupal Wiki

##Instalación Express de D8 para pruebas con Kalabox

```
cd ~/Kalabox;
kbox create drupal8;
```

Le damos nombre al proyecto: `d8`

```
cd d8;
kbox services;
```

Mirar bien los parámetros de conexión interna de la db

```
kbox drush site-install --db-url=mysql://drupal:drupal@d8.kbox.host:32774/database
```


