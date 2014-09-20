## wpaa_create_access_area ##

### Description ###

Fired each time after an access area has been created

#### Arguments: ####
- `$capability` Capability of the newly created access area
- `$cap_title` The title of the access area (what Users will see in the UI)
- `$blog_id` ID of the blog the access area is valid in. On multisite this will be `0` for network wide Access Areas.
- `$insert_id` Table row ID in the database.


#### Example ####
```
function my_create_access_area( $capability , $cap_title , $blog_id , $insert_id ) {
	// do something
}
add_action( 'wpaa_create_access_area','my_create_access_area' , 10 , 4 );
```
