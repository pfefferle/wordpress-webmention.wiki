## Auto-generated Example

```php
/**
 * Callback function for the 'webmention_form_submit_text' filter.
 *
 * @param string $send_webmention 
 * @return string The filtered value.
 */
function my_webmention_form_submit_text_callback( string $send_webmention ) {
    // Your code here.
    return $send_webmention;
}
add_filter( 'webmention_form_submit_text', 'my_webmention_form_submit_text_callback' );
```

## Parameters

- *`string`* `$send_webmention`

## Files

- [templates/endpoint-form.php:137](https://github.com/pfefferle/wordpress-webmention/blob/main/templates/endpoint-form.php#L137)
```php
apply_filters( 'webmention_form_submit_text', __( 'Send Webmention', 'webmention' ) )
```

- [templates/comment-form.php:41](https://github.com/pfefferle/wordpress-webmention/blob/main/templates/comment-form.php#L41)
```php
apply_filters( 'webmention_form_submit_text', __( 'Send Webmention', 'webmention' ) )
```



[← All Hooks](Hooks)
