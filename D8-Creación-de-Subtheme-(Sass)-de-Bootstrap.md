# Sass Subtheme

Links útiles:

 - https://sevaa.com/blog/build-drupal-8-bootstrap-subtheme-sass/  
 - https://drupal-bootstrap.org/api/bootstrap/starterkits%21sass%21README.md/group/sub_theming_sass/8  

### Creación Subtheme

 - Tener ya instalado bootstrap para drupal. Copiar carpeta starterkit/sass a /themes/mitema
 - Renombrar ficheros:

```
rename 's/^THEMENAME/mitema/' THEMENAME.*

desde:

mitema/ 
mitema/config/install
mitema/config/schema
```

Además:
```
mv mitema.starterkit.yml mitema.info.yml
vi mitema.info.yml 
```

### Meterle el Bootstrap

```
[~] git clone https://github.com/twbs/bootstrap-sass
cd webapps/miproyecto/themes/mitema
cp -r ~/bootstap-sass/assets .
mv assets bootstrap
```

### Crear carpeta assets

```
assets  - Will hold all your new editables
assets/images   - Will hold the files to be turned into sprites using Compass
assets/sass   - Will hold all of your custom SCSS files
bootstrap   - Will carry all of the Bootstrap SASS source
img   - Will hold your compiled images/sprites
js   - Carries your compiled JavaScript
```

mover estos ficheros

```
cd themes/mitema/boostrap/stylesheets
[stylesheets] mv _bootstrap.scss ../../../../themes/mitema/assets/sass/
[stylesheets] mv bootstrap/_variables.scss ../../../../themes/mitema/assets/sass/
```

Renombrar _bootstrap.scss a style.scss

Modificar en el fichero style.scss las instancias siguientes

 - `bootstrap/` a `../../bootstrap/stylesheets/bootstrap/` 
 - `@import "../../bootstrap/stylesheets/bootstrap/variables";` a `@import "variables"`


### Customizar apariencia :)

```

themes/mitema/sass 


_default-variables.scss
_overrides.scss

ó

themes/mitema/assets/sass

dependiendo de cómo lo tengas configurado


```

### Compilar

Crear fichero `config.rb` en el root del subtheme

```
http_path = "/themes/mitema"
css_dir = "css"
sass_dir = "assets/sass"
images_dir = "assets/images"
javascripts_dir = "js"
fonts_dir = "bootstrap/fonts/bootstrap"
generated_images_dir = "img"
http_images_path = http_path + "/" + generated_images_dir
http_generated_images_path = http_images_path
output_style = (environment == :production) ? :compressed : :expanded

```

```
gem update --system
gem install compass

```

```
[mitema] compass compile
    write css/style.css
```

### Activar CDN

Desde la UI

### Limpiar cachés

Desde la UI

### Activar Theme

Desde la UI

Ya deberías tener tu theme activado


### JS

https://www.youtube.com/watch?v=OvNYg5fOvdA

### Fonts

Para añadir fonts meter lo siguiente en el fichero info del theme

```
libraries:
  - 'redopenergy/fonts'
```

A continuación podemos definir fonts (ejemplo de fonts de google), lo hacemos desde el fichero libraries del theme

```
  # Roboto Condensed
  remote: https://github.com/google/roboto
  version: 2.136
  license:
    name: Apache License, Version 2.0
    url: http://www.apache.org/licenses/LICENSE-2.0
    gpl-compatible: true
  # Raleway
  remote: https://github.com/impallari/Raleway
  version: 3.001
  license:
    name: SIL Open Font License, Version 1.1
    url: http://scripts.sil.org/OFL
    gpl-compatible: false
  css:
    theme:
      //fonts.googleapis.com/css?family=Roboto+Condensed: { type: external, minified: false }
      //fonts.googleapis.com/css?family=Raleway: { type: external, minified: false }
      css/style.css: {}
```





---
~~
# Less Subtheme

Para mas info ver este [link](http://valuebound.com/resources/blog/how-to-build-your-drupal-8-theme-using-bootstrap-less)

Pasos a seguir:

  1. descargar [bootstrap](https://www.drupal.org/project/bootstrap) a `themes` en el root de drupal 8  
   ```

[themes] ls -la
   total 16K
   drwxr-xr-x  3 pierre pierre 4.0K Feb 10 12:12 .
   drwxr-xr-x 10 pierre pierre 4.0K Feb 10 12:08 ..
   drwxr-xr-x 10 pierre pierre 4.0K Nov 29 08:44 bootstrap
   -rw-r--r--  1 pierre pierre 1.2K Feb 10 12:05 README.txt

   ```
  2. `cd $drupal/themes; mkdir unesco` (donde unesco es el nombre de nuestro subtheme)
  1. `cd $drupal/themes; cp -r bootstrap/starterkits/less/* unesco/` (ojo con el asterisco)
  1. cambiar el nombre de ciertos ficheros: 

  Ejecutar `rename 's/^THEMENAME/unesco/' THEMENAME.*` desde
   ``` 

/themes/unesco 
/themes/unesco/config/install
/themes/unesco/config/schema

   ```
  5. Renombrar `$drupal/themes/unesco/unesco.starterkit.yml` a `unesco.info.yml`
  6. Modificar `$drupal/themes/unesco/unesco.info.yml` con la info pertinente (decidir que regiones vamos a tener)

  7. Obtener los compilados usando CDN: desde la UI ir a `/admin/appearance/settings/unesco`


### CDN Subtheme

https://drupal-bootstrap.org/api/bootstrap/starterkits%21cdn%21README.md/group/sub_theming_cdn/8


---

### Habilitar Less (TODO)



6. Download Bootstrap Source and upload it to “bling” folder. The source directory is named as bootstrap, which  contains the Source Less, JavaScript, and font files.

Desde el Template
```
composer require twbs/bootstrap
```

7. Next compile the less file which will create the style.css file. On compilation the style.css will be filled up all the Drupal specific overrides, Bootstrap CSS and also your custom css.
lessc less/style.less > css/style.css

8. Enable your theme from Drupal UI and you should see the base Bootstrap theme in action.














