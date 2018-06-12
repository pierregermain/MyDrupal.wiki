# Install

A) With Drupal Console

```
drupal module:install devel libraries 
drupal module:install kint search_kint
```

B) With drush

```
drush dl devel, libraries, kint, search_kint
drush en devel, libraries, kint
```

# Activate

Go to `/admin/config/development/` 
and activate Kint (in 2 places)

From code test this:

```
kint('hola');
```

# Twig's

Para habilitar twig debug hacerlo desde el fichero `default.services.yml` (renombrado a `services.yml`) en `/sites/default/`

# Debug 

From Twig:

```
{{ dump(_context|keys) }}
{{ kint(_context|keys) }}

```

From Php:

```
    kint(array_keys($variables));
    dump($variables);
```

# Twig Reference

https://github.com/vito/chyrp/wiki/Twig-Reference
