modulos relacionados:

https://www.drupal.org/project/entity_domain_access (no)
https://www.drupal.org/project/domain_entity
https://www.drupal.org/project/domain_group
https://www.drupal.org/project/domain_site_settings
https://www.drupal.org/project/domain_theme_switch
https://www.drupal.org/project/domain_menus
https://www.drupal.org/project/domain_menu (no)
https://www.drupal.org/project/domain_menu_access (no)
https://www.drupal.org/documentation/modules/domain
Drupal.org

Los q les puse (no) son las alternativas q no prefiero



Buenas, estamos migrando contenidos de un site bastante grande, de Drupal 7 a Drupal 8, para lo cual debo aplicar una estructura de tags en el 7 para que respete un orden establecido en el 8, es mucha información y estoy ulizando el módulo VBO para un tagueo masivo según criterios, pero se me está volviendo tedioso, existe alguna alternativa mas eficiente?

Guido Robertone
Para migraciones grandes ademas de manejar las dependencias y tags suelo hacer un php script para hacer ejecutado en los diff ambientes
Igual mucho no entiendo la duda pero puede atudar

Ulises
Luis
Buenas, estamos migrando contenidos de un site bastante grande, de Drupal 7 a Drupal 8, para lo cual debo aplicar una estructura
Buenas. Entiendo que con Migrate podes descansar en el batch system de Drupal y es mas estable en procesos de muchos elementos, correria en cada cron.
Si lo estas haciendo en local puede ser bastante ligero
¿de cuantos nodos estamos hablando?
Rogelio González
Hola tengo un pequeño problema tengo un multisite en Drupal 8 con bases de datos distintas y el mismo código fuente.. Quiero replicar contenidos de un portal a los demás como me aconsejan que proceda

Johan Rujano
Rogelio González
Hola tengo un pequeño problema tengo un multisite en Drupal 8 con bases de datos distintas y el mismo código fuente.. Quiero rep
Si lo logras avísame please
Rogelio González
Ah varios de la comunidad Drupal les ha echo falta parece

ivan mejia
Rogelio González
Hola tengo un pequeño problema tengo un multisite en Drupal 8 con bases de datos distintas y el mismo código fuente.. Quiero rep
Hace unos días veía una presentación sobre migraciones y mencionaban el módulo de feeds para estar cargando contenido continuamente.
Rogelio González
Deja buscarlo a ver de qué va

Ulises
Rogelio González
Hola tengo un pequeño problema tengo un multisite en Drupal 8 con bases de datos distintas y el mismo código fuente.. Quiero rep
Tengo un proyecto que tenia las mismas necesidades y cuando hice el analisis opte por Domain Access ¿porque preferiste ir por multisite?
Depende el nivel de como quieras compartir contenidos, y cual tipo de contenidos son (si es solo texto, si lleva imagenes, si quieres compartir la entidad...) dependera la mejor forma. Hay varios modulos y metodos.
Rogelio González
Domain Access es para un multisite con una sola base de datos
El mío cada portal tiene su base de datos independiente

Ulises
Claro, en realidad compartes tambien los usuarios y demas si quieres, entonces es muy facil "compartir" el contenido, porque en realidad es el mismo
No se cual era la necesidad de mantener las DB diferentes en ese caso, entiendo que tendras tus razones
Rogelio González
Porque es la forma óptima y recomendada de tener un multisite
Con su instalación independiente

Ulises
No se si es la forma optima, la pregunta es para que necesitabas el multisite especificamente ¿para diferenciar dominios, usuarrios, theme?
Rogelio González
Ulises
No se si es la forma optima, la pregunta es para que necesitabas el multisite especificamente ¿para diferenciar dominios, usuarr
Anja
Sobre todo theme

Ulises
Si era solo por ello, y es mas fuerte la necesidad de compartir contenido, entonces quizas era mejor opcion Domain Access
La integracion mas sencilla para compartir contenido, si es solo texto y algo mas, es que hagas una vista con publicacion RSS, y en el otro sitio con Feeds hagas la importacion de ese RSS... no es muy elegante pero para cosas sencillas funciona
Pero hay opciones mas sofisticadas
Rogelio González
Quiero replicar noticias más bien
Imagen body

Ulises
Tienes que ser mucho mas especificos con los requerimientos. Con lo que me estas contando puedes hacerlo facilmente con RSS/Feeds
Rogelio González
Intentaré con esa variante
Lo que tengo que ver cómo hacer para escoger la noticia que quiero replicar porque no son todas tampoco

Ulises
Al menos has la prueba, te puede llevar unos 20 minutos, y puedes probar si es suficiente para tus necesidades
Rogelio González
Lo que tengo que ver cómo hacer para escoger la noticia que quiero replicar porque no son todas tampoco
Esto lo puedes hacer con algun tipo de campo interno del nodo, y cuando haces la vista lo pones como requerimiento, asi el RSS se genera ya filtrado con solo lo que quieres compartir entre sitios
Rogelio González
Un filtro en la vista o algo así
Ulises
Esto lo puedes hacer con algun tipo de campo interno del nodo, y cuando haces la vista lo pones como requerimiento, asi el RSS s
Si algún tipo de filtro

Jontxu
keopx
Es lo que he encontrado
Gracias lo miraré por curiosidad :)
Gaston Dall Oglio
Ulises
No se si es la forma optima, la pregunta es para que necesitabas el multisite especificamente ¿para diferenciar dominios, usuarr
Hola. Solo para quien le resulte útil, se pueden diferenciar por dominio themes, site settings, menues, y accesos a cualquier entity type no solo node. Aca les copio los enlaces q tengo en un apunte
https://www.drupal.org/project/entity_domain_access (no)
https://www.drupal.org/project/domain_entity
https://www.drupal.org/project/domain_group
https://www.drupal.org/project/domain_site_settings
https://www.drupal.org/project/domain_theme_switch
https://www.drupal.org/project/domain_menus
https://www.drupal.org/project/domain_menu (no)
https://www.drupal.org/project/domain_menu_access (no)
https://www.drupal.org/documentation/modules/domain
Drupal.org
Entity Domain Access
Description This is module provide domain access control for any fieldable entities. Usage Go to settings page admin/structure/domain/entities and ena...
Los q les puse (no) son las alternativas q no prefiero
Rogelio González
Y para mi q ya hice un multisite con distintas base de datos
Quiero desde un portal principal replicar en los demás algunas noticias
Y alguna noticia de los portales que sea importante traerla al principal
Gaston Dall Oglio
Si ya esta en produccion seguiria con multisite, sino lo pasaria a domain access si estas a tiempo
Replicando todo sobre una de las dbs
Pero si vas a seguir con multisite los consejos q te dieron estan ok
Rogelio González
Porque es la forma óptima y recomendada de tener un multisite
Tengo un domain access con todos los paquetes q comparti mas arriba y con postgres 12, anda muy rápido! Pero estamos probando todo aun.