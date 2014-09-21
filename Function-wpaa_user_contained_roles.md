## Description
`wpaa_user_contained_roles( $user_roles = null )`

Get all roles covered by rolenames specified by `$user_roles`.
if `$user_roles`is `null` the current users roles are used.

## Arguments
- `$user_roles` null or one or more Wordpress Rolenames.

## Returns
Array containing the role and all inferior roles.

## Examples
```
// current user is an editor
wpaa_user_contained_roles();
// will return array('subscriber','contributor','author','editor')
```

```
// current user is an editor
wpaa_user_contained_roles( 'editor' );
// will return array('subscriber','contributor','author','editor')
```
