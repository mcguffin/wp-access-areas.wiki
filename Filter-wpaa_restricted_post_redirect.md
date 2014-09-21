## Description
Filter `wpaa_restricted_post_redirect`

Alternative redirect for access restricted posts. 
Through returning something that will evaluate to `false` you can switch off the access restrictions.

## Arguments
- `$redirect` URL your user will be sent to.
- `$forbidden_post_id` ID of the restricted post.
- `$forbidden_post` WP_Post object

## Examples
Sending a user somewhere:
```
// send him away
function my_redirect( $redirect , $forbidden_post_id , $forbidden_post ) {
	return "http://jump-in-a-lake.org/";
}
add_filter('wpaa_restricted_post_redirect','my_redirect' , 10 , 3 );
```

You might like to combine this filter with sophisticated stuff like geolocation, a paywall or alike.
```
// Hide restricted posts only for requests coming from north korea
function my_redirect( $redirect , $forbidden_post_id , $forbidden_post ) {
	$user_country_code = geo_location( $_SERVER['REMOTE_ADDR'], 'countrycode');
		// your own implementation of geo_location()
	if ( 'kp' == $user_country_code )
		return $redirect;
	return false;
}
add_filter('wpaa_restricted_post_redirect','my_redirect' , 10 , 3 );
```