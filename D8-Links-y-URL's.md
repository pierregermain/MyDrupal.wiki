# URL y Link

- La clase [Link](https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Link.php/class/Link/) genera el HTML (<a href>)
- La clase [Url](https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Url.php/class/Url/) tiene la info de una ruta. Sirve para que Link genere el enlace

Ejemplos:

# Links Internos

```
    $url1 = Url::fromRoute('block.admin_display');
    $link1 = Link::fromTextAndUrl(t('Go to internal link'), $url1);
```

