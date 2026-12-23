## Auto-generated Example

```php
/**
 * Callback function for the 'webmention_process_type' filter.
 *
 * @param mixed $WEBMENTION_PROCESS_TYPE 
 * @return mixed The filtered value.
 */
function my_webmention_process_type_callback( WEBMENTION_PROCESS_TYPE ) {
    // Your code here.
    return WEBMENTION_PROCESS_TYPE;
}
add_filter( 'webmention_process_type', 'my_webmention_process_type_callback' );
```

## Parameters

- `WEBMENTION_PROCESS_TYPE`

## Files

- [includes/functions.php:154](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/functions.php#L154)
```php
\apply_filters( 'webmention_process_type', WEBMENTION_PROCESS_TYPE )
```



[← All Hooks](Hooks)
