### Redirect to subdirectory
```
RewriteEngine On

RewriteCond %{REQUEST_URI} !^/some/subdir/projects/.*$
RewriteRule ^(.*)$ /some/subdir/projects/$1 [L]
```

### Redireccionar de un /autores/.* a /autor/.*

Meter este código justo después de la línea que dice **RewriteEngine on**

```
  RewriteRule ^autores/(.*)$ /autor/$1 [R=301,NC,L]
```

