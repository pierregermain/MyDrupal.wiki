# 31 Days of Drupal Migrations
https://agaric.coop/31-days-drupal-migrations

## Understanding the ETL process
 - A migration is a Extract, transform, and load (ETL) procedure.
 - In Drupal, each step is performed by a Migrate plugin:

    - The extract step is provided by [_source_](https://www.drupal.org/docs/8/api/migrate-api/migrate-source-plugins) plugins
    - The transform step is provided by [_process_](https://www.drupal.org/docs/8/api/migrate-api/migrate-process-plugins) plugins. Nice to use: [Migrate Plus](https://www.drupal.org/project/migrate_plus)
    - The load step is provided by [_destination_](https://www.drupal.org/docs/8/api/migrate-api/migrate-destination-plugins-examples) plugins


