- [Trabajando con Ficheros en Drupal 8](#trabajando-con-ficheros-en-drupal-8)
	- [Tipos de ficheros en Drupal](#tipos-de-ficheros-en-drupal)
	- [Clase para trabajar con Ficheros](#clase-para-trabajar-con-ficheros)
	- [Clases para trabajar con Ficheros](#clases-para-trabajar-con-ficheros)
	- [Hooks](#hooks)
	- [Formularios:](#formularios)
		- [Elementos](#elementos)
		- [Pasos para formulario Unmanged:](#pasos-para-formulario-unmanged)

# Trabajando con Ficheros en Drupal 8


## Ficheros públicos y privados

Tipos:

 - públicos: tiene una ruta que equivale a la carpeta real donde está almacenado 
   (Ej. http://example.com/sites/default/files/fichero.txt)

 - privados: No accesible directamente desde la web. Ruta se genera dinámicamente. 
   (Ej. http://example.com/system/files/informes/informe2015.pdf)

A saber:

 - Las rutas se configuran desde el settings.php y se pueden ver desde /admin/config/media/file-system.
 - Por defecto sólo está activado la descarga pública de ficheros.
 - Para activar la descarga privada se hace desde el settings.php con `$settings['file_private_path'] = '/home/username/private';`.
 - La idea es que la ruta privada esté fuera del alcance de drupal.
 - El acceso privado es menos eficiente que el público.
 - para cambiar la ubicación de los ficheros públicos lo hacemos desde el settings.php descomentando `$settings['file_public_path'] = 'sites/default/files';` donde la ruta no lleva barra al principio y es relativa a la instalación de drupal y debe ser accesible desde la web.

## URIs

Al trabajar con ficheros expresamos las rutas en formato **scheme://target** donde:
 - scheme puede ser public o private

Ejemplo:

| uri  | ruta  |
|---|---|
| public://foo/bar/example.txt  | /sites/default/files/foo/bar/example.txt  |

## Tipos de ficheros en Drupal

 - Managed (Gestionados): Representados por Entidades y gestionados con Entity API y los hooks de Drupal.
 - Unmanaged (No gestionados): No son entidades y sólo se pueden gestionar con funciones nativas de PHP.

## Clase para trabajar con Ficheros 

Servicio: file_system (clase [FileSystem](https://api.drupal.org/api/drupal/core!lib!Drupal!Core!File!FileSystem.php/class/FileSystem/8))

Ejemplo:

```
$file_system = \Drupal::service('file_system');

$uri = 'private://foo/bar/example.txt';

$directory = $file_system->dirname($uri);
//devuelve: 'private://foo/bar'

$scheme = $file_system->uriScheme($uri);
//devuelve: 'private'

$filename = $file_system->basename($uri);
//devuelve: 'example.txt

```

```
$file_system = \Drupal::service('file_system');

// crea el directorio foo
$file_system->mkdir('public://foo');

// crea los directorios /bar/baz con permisos 755
$file_system->mkdir('public://bar/baz', 0755, TRUE);

// elimina el directorio foo
$file_system->rmdir('public://foo');
```


## Métodos para trabajar con ficheros

  - Ficheros no gestionados (Unmanaged): (Libro III p. 277)
    - [file.inc](https://api.drupal.org/api/drupal/core!includes!file.inc/group/file/8)

  - Ficheros gestionados (Managed): (Libro III p. 280)
    - [File.php](https://api.drupal.org/api/drupal/core!modules!file!src!Entity!File.php/class/File/8)
    - tablas: 
        - file_managed
        - file.usage

## Hooks 
 - sólo para ficheros gestionados

## Formularios con ficheros: 

### Elementos
 - file:
    - managed: file_managed_save_data()
    - unmanaged: file_save_upload()
 - managed_file

### Pasos para crear formulario con ficheros no gestionados (unmanaged): 
 1. Crear ruta
 2. Crear/scr/Form/Unmanaged.php
 2. 
