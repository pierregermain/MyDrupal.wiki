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

## Automatically

```
drupal site:mode dev
drupal site:mode prod
```

## Manually

Ir a `/admin/config/development/` y activar Kint (en dos sitios)

Desde código hacer:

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