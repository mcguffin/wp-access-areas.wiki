## Description
Filter `wpaa_update_access_area_data`

Alter the update data before an Access Area gets updated.

## Arguments

- `$update_data` Assoc containing the data to be updated.

  ```
	array(3) {
	  ["cap_title"] => string(10) "Some Title" // Title of access area
	  ["blog_id"]   => int(123) // blog id
	  ["id"]        => int(456) // database row id
	}
  ```


## Example
```
function my_update_data( $update_data ) {
	$update_data['cap_title'] .= ' and stuff...';
	return $update_data;
}
add_filter('wpaa_update_access_area_data','my_update_data' );
```
