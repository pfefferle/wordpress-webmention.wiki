
Fires if an Unregistered Comment Type is About to Be Added

## Auto-generated Example

```php
/**
 * Fires if an Unregistered Comment Type is About to Be Added.
 *
 * @param array $commentdata 
 */
function my_webmention_unknown_type_callback( array $commentdata ) {
    // Your code here.
}
add_action( 'webmention_unknown_type', 'my_webmention_unknown_type_callback' );
```

## Parameters

- *`array`* `$commentdata`

## Files

- [includes/class-receiver.php:438](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/class-receiver.php#L438)
```php
\do_action( 'webmention_unknown_type', $commentdata )
```



[← All Hooks](Hooks)
