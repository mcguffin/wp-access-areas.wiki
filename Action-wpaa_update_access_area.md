## wpaa_update_access_area ##

### Description ###

Fired each time after an access area has been changed. 

#### Arguments: ####

- `$access_area_id` Numeric database row ID of the updated Access Area

- `$update_data` Assoc containing the updated Access Area properties:
  ```
	array(3) {
	  ["cap_title"] => string(10) "Some Title" // Title of access area
	  ["blog_id"]   => int(123) // blog id
	  ["id"]        => int(456) // database row id
	}
  ```


#### Example ####
```

function my_update_access_area( $access_area_id , $update_data ) {
	// do something upon update
}
add_action('wpaa_update_access_area','my_update_access_area' , 10 , 2 );
```
