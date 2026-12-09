
Fires if the received webmention is not a response but just an update notification.

## Auto-generated Example

```php
/**
 * Fires if the received webmention is not a response but just an update notification.
 *
 * @param array $commentdata 
 */
function my_webmention_target_updated_notification_callback( array $commentdata ) {
    // Your code here.
}
add_action( 'webmention_target_updated_notification', 'my_webmention_target_updated_notification_callback' );
```

## Parameters

- *`array`* `$commentdata`

## Files

- [includes/class-receiver.php:407](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/class-receiver.php#L407)
```php
\do_action( 'webmention_target_updated_notification', $commentdata )
```



[← All Hooks](Hooks)
