# Permisos

## Home

700

## Root

640


## Files

```
sudo chown -R ec2-user:apache files
```

Desde el /sites/default/files

```
for d in .
do
   find $d -type d -exec chmod ug=rwx,o= '{}' \; #Directorios 770
   find $d -type f -exec chmod ug=rw,o= '{}' \; # Ficheros 660
done
```