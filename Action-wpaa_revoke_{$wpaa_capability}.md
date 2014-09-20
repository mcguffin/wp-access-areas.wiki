## wpaa_revoke_{$wpaa_capability} ##

### Description ###

Fired each time the access area `$wpaa_capability` is taken from a user.

#### Arguments ####
- `$user` WP_User object

#### Example ####
```
function my_revoke_foobar_cap( $user ) {
	// do something
}
$wpaa_capability = 'userlabel_1_foobar',
add_action("wpaa_revoke_{$wpaa_capability}",'my_revoke_foobar_cap' );
```
