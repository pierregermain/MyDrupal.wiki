# Conectarse a la DB

3 maneras de hacerlo:
```
$connection = Database::getConnection();
$connection = \Drupal::database();
$connection = \Drupal::service('database');
```

# Creación Schema

[Schema API](https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Database!database.api.php/group/schemaapi/8): Usamos los ficheros schema para definir cómo guardar nuestros datos en DB

Desde hook_schema() cremos nuestras tablas. Se declara en los ficheros *.install
 
Primero se ejecuta hook_schema y despues hook_install al instalar un módulo.

Ejemplo:

```
/**
 * Implements hook_schema().
 */
function mymodule_schema() {
  $schema['file_usage'] = [
    'description' => 'Track where a file is used.',
    'fields' => [
      'fid' => [
        'description' => 'File ID.',
        'type' => 'int',
        'unsigned' => TRUE,
        'not null' => TRUE,
      ],
      'module' => [
        'description' => 'The name of the module that is using the file.',
        'type' => 'varchar_ascii',
        'length' => DRUPAL_EXTENSION_NAME_MAX_LENGTH,
        'not null' => TRUE,
        'default' => '',
      ],
    ],
    'primary key' => ['fid'],
    'indexes' => [
      'fid_module' => ['fid', 'module'],
    ],
  ];
  return $schema;
}
```

# Tipos de campos muy usados

```
// Autoincrementado
      'id' => [
        'description' => 'ID.',
        'type' => 'serial',
        'unsigned' => TRUE,
        'not null' => TRUE,
      ],
// Status con 0 y 1
      'status' => [
        'description' => 'A flag to indicate true (1) or false (0).',
        'type' => 'int',
        'size' => 'small',
        'not null' => TRUE,
        'default' => 0,
      ],
// Título
      'title' => [
        'description' => 'The node title.',
        'type' => 'varchar',
        'length' => 255,
        'not null' => TRUE,
        'default' => '',
      ],

```

# Trabajar con Schema pragmáticamente

Una vez realizado la conexión ($connection) a la db podemos obtener el schema pragmáticamente

```
$schema = $this->connection->schema();
```

Creación de nueva tabla:
```
$table_definition = [
// ...
];
$schema->createTable('cachetags', $table_definition);
```

Otros métodos de tabla:
```
$schema->dropTable('cachetags');
$schema->renameTable('foo', 'new_name');
$tableExists = $schema->tableExists('foo');
$tables = $schema->findTables('test_%');
$schema->dropField('table_name', 'field_name');
$fieldExists = $schema->fieldExists('table_name', 'field_name');
```

Añadir un nuevo campo:
```
$field_definition = [
// ...
];
$schema->addField('table_name', 'new_field', $field_definition);
```

Cambiar un campo:
```
$field_definition = [
// ...
];
$schema->changeField('table_name', 'field', 'field', $field_definition);
```
## Trabajar con índices
```
$schema->addPrimaryKey('table', ['uid', 'nid']);
$schema->dropPrimaryKey('table');

$schema->addUniqueKey('table', 'name', ['field']);
$schema->dropUniqueKey('table', 'name');
```

Añadir Índice
```
$spec = drupal_get_module_schema('module_name', 'table_name');
$schema->addIndex('bar', 'nid', ['nid'], $spec);
```

Borrar Índice
```
$schema->dropIndex('bar', 'nid');
```

Comprobar si existe un índice:
```
$schema->indexExists('bar', 'nid')
```

# Search through a whole database in Drupal? 
(thanks to @juampynr)
```
drush sql-dump --ordered-dump > dump.sql
egrep -rn 'some regex' dump.sql | cut -c1-100
```