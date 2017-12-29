```
drush dl devel, libraries
drush en devel, libraries, kint
```
Ir a `/admin/config/development/` y activar Kint (en dos sitios)

Para habilitar twig debug hacerlo desde el fichero `default.services.yml` (renombrado a `services.yml`) en `/sites/default/`