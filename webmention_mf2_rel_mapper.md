## Auto-generated Example

```php
/**
 * Callback function for the 'webmention_mf2_rel_mapper' filter.
 *
 * @param mixed $rel_mapper 
 * @return mixed The filtered value.
 */
function my_webmention_mf2_rel_mapper_callback( $rel_mapper ) {
    // Your code here.
    return $rel_mapper;
}
add_filter( 'webmention_mf2_rel_mapper', 'my_webmention_mf2_rel_mapper_callback' );
```

## Parameters

- `$rel_mapper`

## Files

- [includes/handler/class-mf2.php:712](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/handler/class-mf2.php#L712)
```php
\apply_filters( 'webmention_mf2_rel_mapper', $rel_mapper )
```



[← All Hooks](Hooks)
