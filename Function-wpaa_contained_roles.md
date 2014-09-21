## Description
`wpaa_contained_roles( $role )`

Get all roles covered by `$role`.
Unlike [`wpaa_user_contained_roles( )`](Function wpaa_user_contained_roles) you have to pass exactly one WordPress role name here.

## Arguments
- `$role` a WordPress role name

## Returns
Array containing all WordPress role names covered by $role.

## Example
```
wpaa_contained_roles('editor');
// will return array('subscriber','contributor','author','editor')
```
