## wpaa_view_restricted_post ##

### Description ###

Fired when a user tries to view a post he has no access to.

Through the Plugin UI you can specify whether a user gets redirected to a fallback page, is offered a login or simply will see a 404. Anyway, if none of these are suitable for your requirements this is the hook you are looking for.

If you just want to alter the redirect URL the [filer wpaa_restricted_post_redirect](Filter wpaa_restricted_post_redirect) should be your first choice.

#### Arguments: ####
- `$forbidden_post_id` ID of the restricted post.
- `$forbidden_post` WP_Post object

#### Example ####
```
// will mock the locked-out user by printing out the restricted post content
function my_deny( $forbidden_post_id , $forbidden_post ) {
	echo "you are not allowed to acces the post named '{$forbidden_post->post_title}'";
	echo "Sadly you are missing the following content";
	echo $forbidden_post->post_content;
}
add_action('wpaa_view_restricted_post','my_deny' , 10 , 2 );
```
