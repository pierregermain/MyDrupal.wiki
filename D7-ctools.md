# Exportable objects

You will need:
 1. drush ctools commands: https://drushcommands.com/drush-7x/ctools/

## List of drush commands

```
$ drush8 | grep ctools

CTools commands: (ctools)
 ctools-export (ctex)          Export multiple CTools exportable objects directly to code.        
 ctools-export-disable (cted)  Disable CTools exportables.                                                                                                                        
 ctools-export-enable (ctee)   Enable CTools exportables.                                                                                                                           
 ctools-export-info (ctei)     Show available CTools exportable objects.                                                                                                            
 ctools-export-revert (cter)   Revert CTools exportables from changes overridden in the database.                                                                                  
 ctools-export-view (ctev)     View CTools exportable object code output.                         

```

## To disable all views:

```
drush8 ctools-export-disable views_view
```

## To enable all views:

```
$ drush8 ctools-export-enable views_view
```