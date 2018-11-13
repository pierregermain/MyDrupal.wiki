Want to search through a whole database in #Drupal? (thanks to @juampynr)
```
drush sql-dump --ordered-dump > dump.sql
egrep -rn 'some regex' dump.sql | cut -c1-100
```