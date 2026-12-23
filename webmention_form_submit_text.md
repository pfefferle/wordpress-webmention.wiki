## Auto-generated Example

```php
/**
 * Callback function for the 'webmention_form_submit_text' filter.
 *
 * @param mixed $__ 
 * @return mixed The filtered value.
 */
function my_webmention_form_submit_text_callback( $__ ) {
    // Your code here.
    return $__;
}
add_filter( 'webmention_form_submit_text', 'my_webmention_form_submit_text_callback' );
```

## Parameters

- `$__`

## Files

- [templates/comment-form.php:41](https://github.com/pfefferle/wordpress-webmention/blob/main/templates/comment-form.php#L41)
```php
\apply_filters( 'webmention_form_submit_text', \__( 'Send Webmention', 'webmention' ) )
```

- [templates/endpoint-form.php:137](https://github.com/pfefferle/wordpress-webmention/blob/main/templates/endpoint-form.php#L137)
```php
\apply_filters( 'webmention_form_submit_text', \__( 'Send Webmention', 'webmention' ) )
```



[← All Hooks](Hooks)
