# POO EN D7

- Encontramos algunas similitudes en D7 con la POO
- Vamos a ver cosas en D7 que se parecen a la POO

# Historia

 - Hasta D7 no se usó POO por razones de eficiencia.
 - PHP es interpretado, por eso usar POO pierdes eficiencia.
 - PHP adoptó tarde la POO, lo mismo ha pasado con Drupal.
 - D7 necesita PHP 5, por ello hay módulos que usan POO pero la mayoría no lo hacen.

# Conceptos de POO usados en Drupal

## Objetos

En Drupal usamos el concecto de objectos para los siguientes componentes:
 - Modules, Themes, Nodes y Users

### Nodes: 
 - Sirve para crear contenido.
 - Métodos definido en [node.module](https://github.com/drupal/drupal/blob/7.x/modules/node/node.module)
 - Usan bundles para crear tipos de nodos, pero todos pueden usar los métodos definidos en `node.module`

### Modules y Themes:
 - Siguen el Controller pattern en el sentido que usan sus propios funciones y definiendo Hooks.

### Abstracción

La abstracción en D7 la conseguimos con el sistema de hooks. Los hooks se definen en el fichero *.api.php.

Para nodos es el fichero [node.api.php](https://github.com/drupal/drupal/blob/7.x/modules/node/node.api.php)

### Encapsulación

La encapsulación se consigue usando namespaces de PHP. Cada módulo usa define funciones, pero para llamarlas hay que usar el namespace correspondiente.

El problema es que esto es una *conveción* y no es estricto.

#### Métodos Internos

Van precedidos por una barra baja.

Ejemplo:

[_user_categories()](
https://github.com/drupal/drupal/blob/460ff5dc3c577d6139b37bc3467ab5b742371626/modules/user/user.module#L3438)

#### Métodos públicos

NO van precedidos por barra baja, sino que van precedidos por el nombre del módulo

[user_save()](https://github.com/drupal/drupal/blob/460ff5dc3c577d6139b37bc3467ab5b742371626/modules/user/user.module#L422)

### Polimorfismo

Los nodos usan polimorfismo al renderizarse. Cuando se va a renderizar un nodo, no se ve de la misma forma en un theme que en otro. Y no se ve de la misma forma un tipo de nodo que otro, todo eso gracias al polimorfismo

### Herencia

En el caso de themes heredamos el base theme la manera en la que representamos los nodos. Si queremos cambiarlo podemos usar nuevos templates para romper esa herencia.

En el caso de modules todos heredean los hooks, y pueden implementar hooks para romper los métodos por defecto.

# Patrones de Diseño en Drupal (Gang of Four)

## Singleton / Instancia Única

## Decorator / Decorador

## Observer / Observador

## Bridge / Puente

## Chain of Responsibility / Cadena de Responsabilidad

## Command / Orden




# Porque D7 no usa clases

## A ser mejorado

## Varios Paradigmas



















