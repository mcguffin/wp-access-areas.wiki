## Description
`wpaa_user_can_role( $role , $user_role_caps = null )`

Check if the current users capabilites (specified by his roles) cover the capabilities of `$role`.

As retrieving all capabilities for a user requires some computing you can pass all the 
user's capabilities through `$user_role_caps`, if you already declared it somewhere else.
See [`wpaa_get_user_role_caps( $user_roles = null )`](Function wpaa_get_user_role_caps) as well.

## Arguments
- `$role` A WordPress role name to check.
- `$user_role_caps` Array containing all capabilities of a user. If null the current users capabilities are used.