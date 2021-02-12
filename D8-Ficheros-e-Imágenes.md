- [Trabajando con Ficheros en Drupal 8](#trabajando-con-ficheros-en-drupal-8)
	- [Tipos de ficheros en Drupal](#tipos-de-ficheros-en-drupal)
	- [Clase para trabajar con Ficheros](#clase-para-trabajar-con-ficheros)
	- [Clases para trabajar con Ficheros](#clases-para-trabajar-con-ficheros)
	- [Hooks](#hooks)
	- [Formularios:](#formularios)
		- [Elementos](#elementos)
		- [Pasos para formulario Unmanged:](#pasos-para-formulario-unmanged)

# Trabajando con Ficheros en Drupal 8

## Tipos de ficheros en Drupal
 - Managed (Gestionados): Representados por Entidades
 - Unmanaged (No gestionados): No son entidades

## Clase para trabajar con Ficheros 

FileSystem

## Clases para trabajar con Ficheros
  - Ficheros no gestionados (Unmanaged):
    - file.inc
  - Ficheros gestionados (Managed):
    - File.php

## Hooks 
 - sólo para ficheros gestionados

## Formularios: 

### Elementos
 - file:
    - managed: file_managed_save_data()
    - unmanaged: file_save_upload()
 - managed_file

### Pasos para formulario Unmanged: 
 1. Crear ruta
 2. Crear/scr/Form/Unmanaged.php
 2. 
