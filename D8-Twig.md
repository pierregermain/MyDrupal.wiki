# Twig en Drupal


## Comentarios:

```
{# Comentario de una línea #}

{#
Comentario de 
varias líneas
#}
```

## DocBlock

```
{#
/**
* @file
* Short Description
*
* Available variables:
* - variableName: Description.
*
* @see ...
*
* @ingroup ...
*/
#}
```

## Variables

 - Variable simple {{ title }}
 - Variable con atributos (Objeto PHP) {{ foo.bar }}
 - Variable con elementos (Array PHP) {{ foo['bar'] }}
 - Variable con chars especiales: {{ attribute(foo, 'data-bar') }} equivalente a {{ foo.data-bar }}
 
## Comprobaciones

```
{% if foo %}
  <div>{{ foo }}</div>
{% endif %}
```

## Asignaciones

```
{% set foo = 'bar' %}
{% set foo = [1, 2] %}
```

## Variables globales

```
{{ _self }}
{{ _context }}
{{ _charset }}
```

## [Filtros](http://twig.sensiolabs.org/doc/filters/index.html)

```
{{ foo|upper }}

{% filter upper %}
Este texto se convertirá a mayúsculas
{% endfilter %}

{{ 'WELCOME'|lower }}

{{ 'welcome home'|capitalize }}
{# Resultado: Welcome home #}

{{ 'welcome home'|title }}
{# Resultado: Welcome Home #}

{{ "now"|date("d/m/Y") }}
{# Resultado: 13/02/2020 #}

{{ [1, 2, 3]|join }}
{# Resultado: 123 #}

{{ [1, 2, 3]|join(',') }}
{# Resultado: 1,2,3 #}

{% set foo = [3, 2, 4, 1]|sort %}
{# El contenido de la variable for será: [1, 2, 3, 4] #}

{% set count = users|length %}
{# Almacena en la variable count el número de elementos de user #}
```

## Traducción de cadenas

```
{{ 'Not triggered'|t }}

{% trans %}
Submitted by {{ author_name }} on {{ date }}
{% endtrans %}
```

## Placeholder

```
{% set temp = 'The value is < 5' %}
{{ temp|placeholder }}
{# Imprime <em>This value is &lt; 5</em> #}
```

## For

```
<ul>
{% for user in users %}
  <li>{{ user.name }}</li>
{% endfor %}
</ul>
```

```
{% for value, key in items %}
<div class="{{ key }}">{{ value }}</div>
{% endfor %}
```

```
{% for i in range(0, 3) %}
{{ i }},
{% endfor %}
{# Imprime 0, 1, 2, 3 #}
```

## If

```
{% if title|length > 0 %}
<h1>{{ title }}</h1>
{% endif %}
```

p.112







