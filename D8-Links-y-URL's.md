# URL y Link

- La clase [Link](https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Link.php/class/Link/) genera el HTML (<a href>)
- La clase [Url](https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Url.php/class/Url/) tiene la info de una ruta. Sirve para que Link genere el enlace

# Ejemplos:

## Enlaces Internos

```
$url1 = Url::fromRoute('block.admin_display');
$link1 = Link::fromTextAndUrl(t('Go to internal link'), $url1); // Genera el Link que guarda la estructura HTML <a href>
```

### Si necsitas convertir Link a string

```
$link1_string = $link1->toString();
```

## Enlace al home

```
$url3 = Url::fromRoute('<front>');
$link3 = Link::fromTextAndUrl(t('Go to Front page'), $url3);
```

## Enlaces a Entidades

Ejemplo para /node/1

```
$url4 = Url::fromRoute('entity.node.canonical', ['node' => 1]);
$link4 = Link::fromTextAndUrl(t('Link to node/1'), $url4);
```

Si queremos enlazar a la edición o borrado de dicho nodo podemos usar:
'entity.node.edit_form' y 'entity.node.delete_form'.

## Enlace a una URL externa

```
$url6 = Url::fromUri('https://www.example.com');
$link6 = Link::fromTextAndUrl(t('Link to www.example.com'), $url6);
```

## Enlace a una URL interna no registrada

Usamos el método de URL externa
```
$url7 = Url::fromUri('internal:/core/themes/bartik/css/layout.css');
$link7 = Link::fromTextAndUrl(t('Link to layout.css'), $url7);
```

## Añadir atributos al enlace

Se hace sobre el objeto URL. Link los tomará
```
$url8 = Url::fromUri('https://www.drupal.org');
$link_options = array(
  'attributes' => array(
    'class' => array(
      'external-link',
      'list',
    ),
    'target' => '_blank',
    'title' => 'Go to drupal.org',
  ),
);
$url8->setOptions($link_options);
$link8 = Link::fromTextAndUrl(t('Link to drupal.org'), $url8);
```





