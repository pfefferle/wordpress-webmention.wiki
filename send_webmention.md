## Auto-generated Example

```php
/**
 * Callback function for the 'send_webmention' action.
 *
 * @param mixed $source 
 * @param mixed $target 
 */
function my_send_webmention_callback( $source, $target ) {
    // Your code here.
}
add_action( 'send_webmention', 'my_send_webmention_callback', 10, 2 );
```

## Parameters

- `$source`
- `$target`

## Files

- [includes/class-sender.php:150](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/class-sender.php#L150)
```php
\do_action( 'send_webmention', $source, $target )
```



[← All Hooks](Hooks)
