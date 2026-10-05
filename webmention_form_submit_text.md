## Auto-generated Example

```php
/**
 * Callback function for the 'webmention_form_submit_text' filter.
 *
 * @param string $ping_me_ 
 * @return string The filtered value.
 */
function my_webmention_form_submit_text_callback( string $ping_me_ ) {
    // Your code here.
    return $ping_me_;
}
add_filter( 'webmention_form_submit_text', 'my_webmention_form_submit_text_callback' );
```

## Parameters

- *`string`* `$ping_me_`

## Files

- [templates/endpoint-form.php:137](https://github.com/pfefferle/wordpress-webmention/blob/main/templates/endpoint-form.php#L137)
```php
apply_filters( 'webmention_form_submit_text', __( 'Ping me!', 'webmention' ) )
```

- [templates/comment-form.php:40](https://github.com/pfefferle/wordpress-webmention/blob/main/templates/comment-form.php#L40)
```php
apply_filters( 'webmention_form_submit_text', __( 'Ping me!', 'webmention' ) )
```



[← All Hooks](Hooks)
