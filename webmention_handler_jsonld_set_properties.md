## Auto-generated Example

```php
/**
 * Callback function for the 'webmention_handler_jsonld_set_properties' filter.
 *
 * @param array $array 
 * @param mixed $this 
 * @return array The filtered value.
 */
function my_webmention_handler_jsonld_set_properties_callback( array $array, $this ) {
    // Your code here.
    return $array;
}
add_filter( 'webmention_handler_jsonld_set_properties', 'my_webmention_handler_jsonld_set_properties_callback', 10, 2 );
```

## Parameters

- *`array`* `$array`
- `$this`

## Files

- [includes/handler/class-jsonld.php:124](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/handler/class-jsonld.php#L124)
```php
\apply_filters( 'webmention_handler_jsonld_set_properties', array(), $this )
```



[← All Hooks](Hooks)
