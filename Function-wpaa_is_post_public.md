## Description
`wpaa_is_post_public( $post )`

Check if post `$post` (post ID or post object) is visible to the public.

## Arguments
- `$post` Either a numeric Post ID or a post object.

## Returns
Boolean whether a post is visible to public (e.g. search engines, not logged in users)

## Examples
```
wpaa_is_post_public( 1 ); 

// is the same as
$post = get_post( 1 );
wpaa_is_post_public( $post ); 
```
