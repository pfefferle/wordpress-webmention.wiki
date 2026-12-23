## Auto-generated Example

```php
/**
 * Callback function for the 'webmention_comment_template' filter.
 *
 * @param mixed $WEBMENTION_PLUGIN_DIR.'templates/comment.php' 
 * @return mixed The filtered value.
 */
function my_webmention_comment_template_callback( WEBMENTION_PLUGIN_DIR.'templates/comment.php' ) {
    // Your code here.
    return WEBMENTION_PLUGIN_DIR.'templates/comment.php';
}
add_filter( 'webmention_comment_template', 'my_webmention_comment_template_callback' );
```

## Parameters

- `WEBMENTION_PLUGIN_DIR.'templates/comment.php'`

## Files

- [includes/class-comment.php:289](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/class-comment.php#L289)
```php
\apply_filters( 'webmention_comment_template', WEBMENTION_PLUGIN_DIR . 'templates/comment.php' )
```

- [includes/class-comment.php:344](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/class-comment.php#L344)
```php
\apply_filters( 'webmention_comment_template', WEBMENTION_PLUGIN_DIR . 'templates/comment.php' )
```



[← All Hooks](Hooks)
