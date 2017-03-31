# En Pantheon

Hacer lo siguiente desde UI

1. Modo Mantenimiento
2. Backup

# En Local: Usando [Kalabox](https://github.com/kalabox/kalabox) basado en docker

1. Hacer deploy en local con Kalabox desde el [GUI](http://pantheon.kalabox.io/en/stable/users/gui/)
2. Si no jala el GUI: usa el CLI de Kalabox para ver los errores
3. Acuérdate de tener los puertos 80, 443 libres ya que Kalabox los va a necesitar

### Día a Día con Kalabox

Comandos muy usados

```
cd ~/Kalabox/miproyecto

kbox list
kbox restart
kbox services
kbox rebuild
kbox drush
kbox bower
kbox
```

Más info en:

 - [Pantheon > Kalabox](https://pantheon.io/docs/kalabox/)
 - [Kalabox > Pantheon](http://pantheon.kalabox.io/en/stable/users/cli/)
 - [Kalabox > Docs > cli](http://docs.kalabox.io/en/stable/users/cli/)

# Links Vieja Escuela para hacer deploy de pantheon en local

https://pantheon.io/docs/settings-php/  
https://pantheon.io/docs/local-development/


 
