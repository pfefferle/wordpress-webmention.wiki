
Filter the mapping of HTTP status codes to Webmention error codes.

## Auto-generated Example

```php
/**
 * Filter the mapping of HTTP status codes to Webmention error codes.
 *
 * @param array $error_codes 
 * @return array The filtered value.
 */
function my_webmention_http_error_codes_callback( array $error_codes ) {
    // Your code here.
    return $error_codes;
}
add_filter( 'webmention_http_error_codes', 'my_webmention_http_error_codes_callback' );
```

## Parameters

- *`array`* `$error_codes` Map of HTTP status code to `WP_Error` code.

## Files

- [includes/class-response.php:404](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/class-response.php#L404)
```php
\apply_filters(
			'webmention_http_error_codes',
			array(
				404 => 'resource_not_found',
				410 => 'resource_deleted',
				451 => 'resource_removed',
			)
		)
```



[← All Hooks](Hooks)
