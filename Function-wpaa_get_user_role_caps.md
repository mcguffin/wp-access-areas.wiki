## Description
`wpaa_get_user_role_caps( $user_roles = null )`

Get all capabilities of the roles specified by `$user_roles`.
Without arguments the function will return all capabilities the current user has.

The return value is the second argument passed to [`wpaa_user_can_role()`](Function wpaa_user_can_role).

## Arguments
- `$user_roles` null or a WordPress role name or an array of role names.

## Returns
Associative Array with WordPress capability names as Keys and boolean values

## Example
```
$contributor_caps = wpaa_get_user_role_caps( 'contributor' );
var_dump( $contributor_caps );
/*
array(6) {
  ["edit_posts"]=>
  bool(true)
  ["read"]=>
  bool(true)
  ["level_1"]=>
  bool(true)
  ["level_0"]=>
  bool(true)
  ["delete_posts"]=>
  bool(true)
}
*/
```