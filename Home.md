# MyDrupal Wiki

## Attempting to re-run cron while it is already running.

```
DELETE FROM semaphore WHERE name='cron'
```
## Examples

https://git.drupalcode.org/project/examples

## Cache

- [Disable Drupal 8 caching during development](https://www.drupal.org/node/2598914)
- [Enable Drupal 8 caching during development](https://www.dx-experts.nl/blog/2017/drupal-8-development-caching)

TODO: Sniff code

 i use in my IDE Code sniffer with coder from Drupal.org , but if I want quicly I'm using this:
you go to CMD and run:
docker run -it --rm -v "%cd%":/app -w /app hussainweb/drupal-code-quality:latest phpcs --standard=Drupal,DrupalPractice,DrupalSecure --extensions=php,module,inc,install,test,profile,theme .


on your directory you want to check
with code sniffer I have Drupal,DrupalPractice

or

https://glamanate.com/blog/proper-introduction-drupal-check?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_388_05_16_2019