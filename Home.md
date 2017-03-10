#MyDrupal Wiki

##Instalación Express de D8 para pruebas con Kalabox

```
cd Kalabox;
kbox create drupal8;
### Le damos nombre al proyecto: myd8
cd myd8;
kbox services;
kbox drush site-install --db-url=mysql://drupal:drupal@myd8.kbox.host:32774/drupal

Installation complete.  User name: admin  User password: YaoEtpmmsW  [ok]
Congratulations, you installed Drupal! 
```

