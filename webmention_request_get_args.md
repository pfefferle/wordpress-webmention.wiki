## Auto-generated Example

```php
/**
 * Callback function for the 'webmention_request_get_args' filter.
 *
 * @param mixed $args 
 * @return mixed The filtered value.
 */
function my_webmention_request_get_args_callback( $args ) {
    // Your code here.
    return $args;
}
add_filter( 'webmention_request_get_args', 'my_webmention_request_get_args_callback' );
```

## Parameters

- `$args`

## Files

- [includes/class-request.php:96](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/class-request.php#L96)
```php
\apply_filters( 'webmention_request_get_args', $args )
```



[← All Hooks](Hooks)
