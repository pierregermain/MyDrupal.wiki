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

#### Redireccionar links de registro de /user/.* a /mympage/
```
  RewriteEngine on
  RewriteRule ^user/$ /mypage/ [R=301,NC,L]
  RewriteRule ^user/password$ /mypage/ [R=301,NC,L]
  RewriteRule ^user/login$ /mypage/ [R=301,NC,L]
  RewriteRule ^user/register$ /mypage/ [R=301,NC,L]
```

### Htpassword

 1. Crear el fichero con el comando correspondiente en /etc/apache2
      
```
 htpasswd -c ./.htpasswd pierre
```
 2. darle los permisos correspondientes tipo www-data
 3. configurar el <Directory> para que use dicho ficherito

```
        # Require all granted
        AuthType Basic
        AuthName "Restricted Content"
        AuthUserFile /etc/apache2/.htpasswd
        Require valid-user
```

