## Description
`wpaa_user_can_accessarea( $cap , $args = array() )`

Basically a wrap around WordPress‘ `current_user_can( $cap , $args )` with the exception that
on single Site installs the function will always return `true` for administrators, and on multisites always `true` for super admins.

## Arguments
- `$cap` A capability or role name.
- `$args` to be passed to WPs `current_user_can( $cap )` function, e.g. a post ID or alike.
