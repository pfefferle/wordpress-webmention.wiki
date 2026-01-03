## Auto-generated Example

```php
/**
 * Callback function for the 'webmention_success_message' filter.
 *
 * @param mixed $esc_html__ 
 * @return mixed The filtered value.
 */
function my_webmention_success_message_callback( $esc_html__ ) {
    // Your code here.
    return $esc_html__;
}
add_filter( 'webmention_success_message', 'my_webmention_success_message_callback' );
```

## Parameters

- `$esc_html__`

## Files

- [includes/class-receiver.php:412](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/class-receiver.php#L412)
```php
apply_filters( 'webmention_success_message', esc_html__( 'Webmention was successful', 'webmention' ) )
```

- [includes/class-receiver.php:488](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/class-receiver.php#L488)
```php
apply_filters( 'webmention_success_message', esc_html__( 'Webmention was successful', 'webmention' ) )
```



[← All Hooks](Hooks)
