# Obtener el usuario actual

 - Servicio: `current_user`
 - Clase: [Drupal\Core\Session\AccountProxy](https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Session!AccountProxy.php/class/AccountProxy/8)

Métodos más usados:
 - getAccountName()
 - getDisplayName()
 - getEmail()
 - getRoles
 - id()
 - isAnonymous()
 - isAuthenticated()
 - hasPermission($permission)
 - etc.

# Control de Acceso y cachear acceeso por usuario

```
  protected function blockAccess(AccountInterface $account) {
    if ($this->currentUser->hasPermission('access content')) {
      $result =  AccessResult::allowed();
    }
    else {
      $result = AccessResult::forbidden();
    }
    $result->cachePerUser();
    return $result;
  }
```

Métodos mas usados

 - getCacheMaxAge(). Devuelve el tiempo de caché para este objeto de validación, disponible en la propiedad $this->cacheMaxAge.
 - addCacheContexts(). Añade contextos o condiciones adicionales de caché.
 - cachePerPermissions(). Añade el contexto de caché 'user.permissions', indicando que el resultado de la validación AccessResult se puede cachear por permisos.
 - cachePerUser(). Añade el contexto de caché 'user', indicando que el resultado de la validación AccessResult se puede cachear por usuario.
