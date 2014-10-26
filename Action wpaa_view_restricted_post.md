## Description
Action `wpaa_view_restricted_post`

Fired when a user tries to view a post he has no access to.

Through the Plugin UI you can specify whether a user gets redirected to a fallback page, is offered a login or simply will see a 404. Anyway, if none of these are suitable for your requirements this is the hook you are looking for.

If you just want to alter the redirect URL the [filer wpaa_restricted_post_redirect](../Filter wpaa_restricted_post_redirect) should be your first choice.

## Arguments 
- `$forbidden_post_id` ID of the restricted post.
- `$forbidden_post` WP_Post object

## Examples
### Basic example:
This will print a message followed by the post content the current user isn‘t allowed to see.
```
// will mock the locked-out user by printing out the restricted post content
function my_deny( $forbidden_post_id , $forbidden_post ) {
	echo "You are not allowed to acces the post named '{$forbidden_post->post_title}'";
	echo "Sadly you are missing the following content:";
	echo $forbidden_post->post_content;
}
add_action('wpaa_view_restricted_post','my_deny' , 10 , 2 );
```

### Advanced example
This will redirect logged in user to different locations, depending on the reason why they are locked out from a certain post. We assume that there are three additional roles called `freebird`, `pro_user` and `premium_user` (See [Inferior Roles](../Inferior Roles) ). Additionally there are three pages (`membership/free`,`membership/pro`, `membership/premium`), each one describing the benefits of a certain kind of membership.

See [wpaa_user_can](../Function wpaa_user_can) as well.

```
function wpaa_set_behaviour_by_required_role( $post_id , $post ) {
	$post = get_post( $post_id );
	if ( is_user_logged_in() ) {
		if ( ! wpaa_user_can( 'freebird' ) && $post->post_view_cap == 'freebird' ) { // user denied because of no membership at all
			wp_redirect( 'membership/free' );
			exit();
		} else if ( ! wpaa_user_can( 'pro_user' ) && $post->post_view_cap == 'pro_user' ) { // user denied because of no pro membership
			wp_redirect( 'membership/pro' );
			exit();
		} else if ( ! wpaa_user_can( 'premium_user' ) && $post->post_view_cap == 'premium_user' ) { // user denied because of no premium membership
			wp_redirect( 'membership/premium' );
			exit();
		} 
	}
}
add_action('wpaa_view_restricted_post',array( &$this , 'wpaa_set_behaviour_by_required_role') , 10 , 2 );
```
