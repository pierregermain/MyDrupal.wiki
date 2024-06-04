# Hacer login con usuario que tiene todos los permisos del site

```
    $user = $this->createUser();
    $permissions = array_keys(\Drupal::service('user.permissions')->getPermissions());
    $role_id = $this->createRole($permissions);
    $user->addRole($role_id);
    $user->save();
    $this->drupalLogin($user);
```