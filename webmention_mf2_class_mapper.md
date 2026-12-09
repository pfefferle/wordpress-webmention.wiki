## Auto-generated Example

```php
/**
 * Callback function for the 'webmention_mf2_class_mapper' filter.
 *
 * @param mixed $class_mapper 
 * @return mixed The filtered value.
 */
function my_webmention_mf2_class_mapper_callback( $class_mapper ) {
    // Your code here.
    return $class_mapper;
}
add_filter( 'webmention_mf2_class_mapper', 'my_webmention_mf2_class_mapper_callback' );
```

## Parameters

- `$class_mapper`

## Files

- [includes/handler/class-mf2.php:682](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/handler/class-mf2.php#L682)
```php
\apply_filters( 'webmention_mf2_class_mapper', $class_mapper )
```



[← All Hooks](Hooks)
