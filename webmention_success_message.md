
Filters the message that is returned when a Webmention was received successfully.

## Auto-generated Example

```php
/**
 * Filters the message that is returned when a Webmention was received successfully.
 *
 * @param string $message 
 * @return string The filtered value.
 */
function my_webmention_success_message_callback( string $message ) {
    // Your code here.
    return $message;
}
add_filter( 'webmention_success_message', 'my_webmention_success_message_callback' );
```

## Parameters

- *`string`* `$message` The success message.

## Files

- [includes/class-receiver.php:416](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/class-receiver.php#L416)
```php
\apply_filters( 'webmention_success_message', \esc_html__( 'Thank you! Your Webmention has been received.', 'webmention' ) )
```

- [includes/class-receiver.php:502](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/class-receiver.php#L502)
```php
\apply_filters( 'webmention_success_message', \esc_html__( 'Thank you! Your Webmention has been received.', 'webmention' ) )
```



[← All Hooks](Hooks)
