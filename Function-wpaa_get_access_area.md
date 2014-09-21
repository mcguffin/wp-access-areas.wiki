## Description
`wpaa_get_access_area( $identifier )`

Returns the access area object assiciated with `$identifier`. 

## Arguments
- `$identifier` Either a numeric database id or a access area capability name.

## Example
```
$aa = wpaa_get_access_area( 'userlabel_1_foobar' );
var_dump($aa);
/* output:
object(stdClass)#4 (4) {
  ["ID"]=>
  string(1) "123"
  ["cap_title"]=>
  string(5) "FooBar"
  ["capability"]=>
  string(17) "userlabel_1_foobar"
  ["blog_id"]=>
  string(1) "1"
}
*/