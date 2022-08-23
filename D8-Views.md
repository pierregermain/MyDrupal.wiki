# Views Suggestions

En Drupal 8 y 9 los views suggestions que salen al hacer debug no funcionan:
 - https://www.drupal.org/project/drupal/issues/2839945
 - https://www.drupal.org/project/drupal/issues/2923634

Pero, si se puede sobreescribir vistas usando suggestions aunque no funcionen. La sintaxis usada es la siguiente:

```
 $suggestions[] = 'views_view__' . $view->id();
 $suggestions[] = 'views_view__' . $view->current_display;
 $suggestions[] = 'views_view__' . $view->id() . '__' . $view->current_display;
```

Eso significa que si queremos por ejemplo:
 1. crear un twig template para la view llamada "pe_primary" usaríamos el siguiente twig:  
    ```views-view--pe-primary.html.twig```
 2. crear un twig template para el bloque "block_1" de la view llamada "pe_primary" usaríamos el siguiente twig:  
    ```views-view--pe-primary--block-1.html.twig```

