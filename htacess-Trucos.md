Hola Chicos

### Redireccionar de un /autores/.* a /autor/.*

Meter este código justo después de la línea que dice **RewriteEngine on**

```
  RewriteRule ^autores/(.*)$ /autor/$1 [R=301,NC,L]
```