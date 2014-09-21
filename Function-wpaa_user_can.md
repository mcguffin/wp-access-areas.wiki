## Description
`wpaa_user_can( $cap , $args = array() )`

Basically this is a wrap around WordPress‘ `current_user_can()` function, with the exception that it will also check for inferior roles. (See [this article](Inferior Roles) for details)

Will return `true` if one the following conditions is met:
- If `$cap` is an access area capability name: the user is in the specified access area
- If `$cap` is a WP-role: the user has the specified role or a superior role
- `current_user_can( $cap , $args )` is `true` (see WP function reference for [`current_user_can`](http://codex.wordpress.org/Function_Reference/current_user_can))

## Arguments
- `$cap` Either an Access Area capability, a WordPress role name or a wordpress capability like `publish_posts`.
- `$args` Arguments passed to WordPress `current_user_can` function if `$cap` is neither a rolename nor an access area capability.

