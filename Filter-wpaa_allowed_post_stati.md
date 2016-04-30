## Description
Filter `wpaa_allowed_post_stati`

You can 

## Arguments

- `$post_stati` Assoc containing allowd post statuses. Keys: post status, Values: post staus object (as returned by [get_post_status_object](https://developer.wordpress.org/reference/functions/get_post_status_object/).


## Example
```
function my_post_stati( $post_stati ) {
	// remove pending review from allowed post statuses
	if ( isset( $post_stati['pending'] ) {
		unset( $post_stati['pending'] );
	}
	return $post_stati;
}
add_filter('wpaa_allowed_post_stati','my_post_stati' );
```
