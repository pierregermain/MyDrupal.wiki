- [PHPSTORM + DOCKER COMPOSE](#phpstorm--docker-compose)
	- [PHPSTORM CONFIGURATION](#phpstorm-configuration)
		- [PHP](#php)
		- [PHP > DEBUG](#php--debug)
		- [PHP > DBGp Proxy](#php--dbgp-proxy)
		- [PHP > Servers](#php--servers)
		- [PHP > Composer](#php--composer)
		- [Build > Docker](#build--docker)
	- [Drush config](#drush-config)
	- [Executing a test from cmd](#executing-a-test-from-cmd)
- [Debug automatic testing](#debug-automatic-testing)


# PHPSTORM + DOCKER COMPOSE

FIRST: HAVE A LOOK AT docker-compose.json: You need a image with -dev

## PHPSTORM CONFIGURATION

### PHP

![image](https://github.com/pierregermain/MyDrupal/assets/6091588/f1a0ea0f-be06-494f-ab95-b3d4bf4f7d61)

Important: Configure CLI Interpreter (The name "web" is important). You need to import using: Add from Docker, SSH, Docker Compose, Vagrant > Docker Compose
![image](https://github.com/pierregermain/MyDrupal/assets/6091588/25238b24-ee97-4d3d-bbd8-c56fd62b9088)


![image](https://github.com/pierregermain/MyDrupal/assets/6091588/aa0e1b5c-a00d-46f6-bf8b-febb192458be)



### PHP > DEBUG

![image](https://github.com/pierregermain/MyDrupal/assets/6091588/a7b8da11-a071-4001-9d80-6894b6d9b9e0)

### PHP > DBGp Proxy

![image](https://github.com/pierregermain/MyDrupal/assets/6091588/053c6e94-71b7-4d64-aa81-2c82b5b3481a)

### PHP > Servers

To know the server url do: docker-compose exec web pwd



![image](https://github.com/pierregermain/MyDrupal/assets/6091588/e2f801d7-6b0b-4842-a715-7565b48a066b)

### PHP > Composer

![image](https://github.com/pierregermain/MyDrupal/assets/6091588/4c71c256-7c70-4165-b587-ad8cf99eaaf1)

### Build > Docker

![image](https://github.com/pierregermain/MyDrupal/assets/6091588/b5b30443-d920-48cf-97ba-b65d7dfbc96a)

## Drush config

```
$ alias dcdrush='docker-compose exec web ./vendor/bin/drush '
$ dcdrush status
Drupal version   : 10.2.4                                     
Site URI         : http://web:8080/build                      
DB driver        : mysql                                      
DB hostname      : mysql                                      
DB port          : 3306                                       
DB username      : root                                       
DB name          : ...                     
Database         : Connected                                  
Drupal bootstrap : Successful                                 
Default theme    : olivero                                    
Admin theme      : claro                                      
PHP binary       : /usr/bin/php8.1                            
PHP config       : /etc/php/8.1/cli/php.ini                   
PHP OS           : Linux                                      
PHP version      : 8.1.27                                     
Drush script     : /var/www/html/vendor/bin/drush             
Drush version    : 12.4.4.0                                   
Drush temp       : /tmp                                       
Drush configs    : /var/www/html/vendor/drush/drush/drush.yml 
                   /var/www/html/build/drush/drush.yml        
Install profile  : minimal                                    
Drupal root      : /var/www/html/build                        
Site path        : sites/default                              
Files, Public    : sites/default/files                        
Files, Private   : sites/default/files/private                
Files, Temp      : /tmp  
```                          

## Executing a test from cmd

```
$ docker-compose exec -e XDEBUG_SESSION=1 web ./vendor/bin/phpunit ./build/modules/custom/(...)/CorporateCountriesFilterTest.php
```

# Debug automatic testing

```
  /**
   * Debug content to web/sites/default/files/debug.html.
   * chmod 777 that file before using this function
   */
  function debugToFile(){
    //$meta = "<meta http-equiv='refresh' content='3' >";
    $page = $this->getCurrentPageContent();
    $content = $page ; //preg_replace('/(<html[^>]*>)/', '$1' . $meta, $page);
    $file_path = '/var/www/html/web/sites/default/files/debug.html';

    // Open the file for writing.
    $file = fopen($file_path, 'w');

    // Check if the file was opened successfully.
    if ($file) {
      // Write content to the file.
      fwrite($file, $content);

      // Close the file handle.
      fclose($file);

      // Return TRUE indicating success.
      return TRUE;
    } else {
      // Return FALSE indicating failure.
      return FALSE;
    }
  }

```


