Pasos a seguir:

  1. 1) descargar bootstrap a `themes` en el root de drupal 8
  1. 2) `cd themes; mkdir unesco` (donde unesco es el nombre de nuestro subtheme)
  1. 3) `cd themes; cp -r bootstrap/starterkits/less/* unesco/` (ojo con el asterisco)
  1. 4) cambiar el nombre de ciertos ficheros: 
`cd themes/unesco; rename 's/^THEMENAME/unesco/' THEMENAME.*`
`cd themes/unesco/config/install;rename 's/^THEMENAME/unesco/' THEMENAME.*`
`cd themes/unesco/config/schema;rename 's/^THEMENAME/unesco/' THEMENAME.*`







