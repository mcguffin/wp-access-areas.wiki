Unlike the [WordPress core roles and capabilities](https://codex.wordpress.org/Roles_and_Capabilities) the Access Area plugin understands WordPress roles as a hierarchical system. The role hierarchy is ascertained by the set of capabilites assigned to a role. If the role of your currently logged in user contains at least all capabilites of any other role these other he will be asumed to have these inferior roles as well.

Lets have look at an example to clearify this. We assume the currently looged in user is an editor. Asking WordPress `current_user_can('editor')` will return `true`. When asked if our user could also be a `author` (like that: `current_user_can('author')`) WordPress will deny this although our user has at least all the permissions specified in the `author` role. 

The [`wpaa_user_can()`](Function wpaa_user_can) function behaves different. If asked the same question (can our `editor` also do `author`?) it will say ‘Yes, he can’, because `author` is considered an inferior role of `editor`. 

```
// assume that an editor is logged in

// What WordPress will tell us about an editors permissions:
current_user_can('editor'); // true
current_user_can('author'); // false for inferior role
current_user_can('administrator'); // false for superior role.

// WP Access Areas advances a slightly different opinion:
wpaa_user_can('editor'); // true
wpaa_user_can('author'); // true for any inferior role
wpaa_user_can('administrator'); // false
```

## Good for you. What can I do with it?

Lets assume your site offers a free membership, a pro account and a premium account. The freebies might choose out of some hundred artikels, the pros go with a few thousands, and the premium clients get everything.

One way would to assign user permissions would be to create three access areas ‘Free', ‘Pro' and ‘Premium'. Your premium users would get all of them, Pros would get ‘Free' and ‘Pro' and the freebirds would just have the ‘Free' one checked. Anyway this would mean that you respectively would have check three checkboxes in every user account, plus a good chance to make a mistake e.g. by forgetting to give ‘Pro' Access to a premium Account. The result: rage, tears & support request. Not good.

A more straight forward way to achieve your goal would be to use the WordPress role system. Create a role for any of your membership levels and assign appropriate custom capabilities to each role. Might look like this:


| Role / capability | read | free_membership  |  pro_membership | premium_membership |
|-------------------|------|------------------|-----------------|--------------------|
| Free Member       | yes  |       yes        |                 |                    |
| Pro Member        | yes  |       yes        |      yes        |                    |
| Premium Member    | yes  |       yes        |      yes        |        yes         |


In PHP this could look very much like this (run this code only once):
```
$role_id = 'free-member';
$role_name = 'Free Member';
$caps = array('read','free_membership');
if ( is_null( get_role( $role_id ) ) ) {
	$caps_to_add = array();
	foreach ( $caps as $cap )
		$caps_to_add[$cap] = true;
	
	add_role( $role_id , $role_name ,  $caps_to_add );
}

$role_id = 'pro-member';
$role_name = 'Pro Member';
$caps[] = 'pro_membership';
if ( is_null( get_role('free-member') ) ) {
	$caps_to_add = array();
	foreach ( $caps as $cap )
		$caps_to_add[$cap] = true;
	
	add_role( $role_id , $role_name ,  $caps_to_add );
}
$role_id = 'premium-member';
$role_name = 'Premium Member';
$caps[] = 'premium_membership';
if ( is_null( get_role('free-member') ) ) {
	$caps_to_add = array();
	foreach ( $caps as $cap )
		$caps_to_add[$cap] = true;
	
	add_role( $role_id , $role_name ,  $caps_to_add );
}
```

When publishing premium content you‘d simply need to set the ‘Who can read' property to the ‘Premium Member' role. 

If you don‘t have access to the PHP level or simply do not feel comfortable to put arbitrary code in a production system the [User Role Editor](https://wordpress.org/plugins/user-role-editor/) plugin might be your tool.