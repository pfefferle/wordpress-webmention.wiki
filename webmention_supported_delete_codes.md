## Auto-generated Example

```php
/**
 * Callback function for the 'webmention_supported_delete_codes' filter.
 *
 * @param array $string_list 
 * @return array The filtered value.
 */
function my_webmention_supported_delete_codes_callback( array $string_list ) {
    // Your code here.
    return $string_list;
}
add_filter( 'webmention_supported_delete_codes', 'my_webmention_supported_delete_codes_callback' );
```

## Parameters

- *`array`* `$string_list`

## Files

- [includes/class-receiver.php:756](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/class-receiver.php#L756)
```php
\apply_filters(
			'webmention_supported_delete_codes',
			array(
				'resource_not_found',
				'resource_deleted',
				'resource_removed',
			)
		)
```



[← All Hooks](Hooks)
