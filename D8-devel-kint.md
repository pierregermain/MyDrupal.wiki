```
drush dl devel, libraries, kint, search_kint
drush en devel, libraries, kint
```
Ir a `/admin/config/development/` y activar Kint (en dos sitios)

Desde código hacer:

```
kint('hola');
```

Para habilitar twig debug hacerlo desde el fichero `default.services.yml` (renombrado a `services.yml`) en `/sites/default/`