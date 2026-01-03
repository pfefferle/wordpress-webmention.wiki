## Auto-generated Example

```php
/**
 * Callback function for the 'webmention_comment_form' filter.
 *
 * @param mixed $WEBMENTION_PLUGIN_DIR.'templates/comment-form.php' 
 * @return mixed The filtered value.
 */
function my_webmention_comment_form_callback( WEBMENTION_PLUGIN_DIR.'templates/comment-form.php' ) {
    // Your code here.
    return WEBMENTION_PLUGIN_DIR.'templates/comment-form.php';
}
add_filter( 'webmention_comment_form', 'my_webmention_comment_form_callback' );
```

## Parameters

- `WEBMENTION_PLUGIN_DIR.'templates/comment-form.php'`

## Files

- [includes/functions.php:616](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/functions.php#L616)
```php
apply_filters( 'webmention_comment_form', WEBMENTION_PLUGIN_DIR . 'templates/comment-form.php' )
```



[← All Hooks](Hooks)
