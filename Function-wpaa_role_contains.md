## Description
`wpaa_role_contains( $container , $contained )`

Check if role `$contained` is covered by role `$container`.

## Arguments
- `$container` A WordPress role name.
- `$contained` Another WordPress role name.

## Return
Boolean whether a role is covered by another role.

## Examples
```
wpaa_role_contains('editor',`contributor`); // true
wpaa_role_contains('editor',`editor`); // true
wpaa_role_contains('author',`editor`); // false
```
