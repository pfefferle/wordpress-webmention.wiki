
Fires if Error is Returned from Filter.

Added to support deletion.

## Auto-generated Example

```php
/**
 * Fires if Error is Returned from Filter.
 * 
 * Added to support deletion.
 *
 * @param array $commentdata 
 */
function my_webmention_data_error_callback( array $commentdata ) {
    // Your code here.
}
add_action( 'webmention_data_error', 'my_webmention_data_error_callback' );
```

## Parameters

- *`array`* `$commentdata`

## Files

- [includes/class-receiver.php:389](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/class-receiver.php#L389)
```php
\do_action( 'webmention_data_error', $commentdata )
```



[← All Hooks](Hooks)
