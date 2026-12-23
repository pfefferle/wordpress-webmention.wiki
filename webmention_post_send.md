## Auto-generated Example

```php
/**
 * Callback function for the 'webmention_post_send' action.
 *
 * @param mixed $response 
 * @param mixed $source 
 * @param mixed $target 
 * @param mixed $post_id 
 */
function my_webmention_post_send_callback( $response, $source, $target, $post_id ) {
    // Your code here.
}
add_action( 'webmention_post_send', 'my_webmention_post_send_callback', 10, 4 );
```

## Parameters

- `$response`
- `$source`
- `$target`
- `$post_id`

## Files

- [includes/class-sender.php:246](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/class-sender.php#L246)
```php
\do_action( 'webmention_post_send', $response, $source, $target, $post_id )
```



[← All Hooks](Hooks)
