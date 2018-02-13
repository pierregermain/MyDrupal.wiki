# Docker4Drupal by Wodby

Steps:

1) Edit /etc/hosts

```
# docker4drupal
127.0.0.1 drupal.docker.localhost
127.0.0.1 pma.drupal.docker.localhost
127.0.0.1 portainer.drupal.docker.localhost
```

1) Install Docker https://get.docker.com/

```
   $ curl -fsSL get.docker.com -o get-docker.sh
   $ sh get-docker.sh
```

2) Install Docker compose 

https://docs.docker.com/compose/install/


3) get the docker `docker-compose.yml` file and edit it
4) run `docker-compose up -d`
5) Configure : 
  - https://wodby.com/stacks/drupal/docs/local/quick-start/  

Permissions

  - https://wodby.com/stacks/drupal/docs/local/permissions/

```
sudo groupadd -r -g 82 alpine-www-data
sudo usermod -a -G alpine-www-data $(id -un)
```

6) Configure my project

```
 sudo chmod 0775 .
 mkdir web
```

7) If you get problems with file not found have a look at:

```
docker-compose config
docker-compose exec nginx ls -lah /var/www/html/
docker-compose exec nginx ls -lah /var/www/html/web
docker-compose exec php ls -lah /var/www/html/
docker-compose exec php ls -lah /var/www/html/web
```

# References

https://github.com/wodby/docker4drupal  
https://weknowinc.com/blog/switching-vagrant-docker  
https://www.youtube.com/watch?v=xk5Q1Q9g3rQ  
https://es.slideshare.net/WEBSOLUTIONSHR/docker4drupal-21-for-development  

