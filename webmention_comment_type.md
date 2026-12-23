## Auto-generated Example

```php
/**
 * Callback function for the 'webmention_comment_type' filter.
 *
 * @param mixed $WEBMENTION_COMMENT_TYPE 
 * @return mixed The filtered value.
 */
function my_webmention_comment_type_callback( WEBMENTION_COMMENT_TYPE ) {
    // Your code here.
    return WEBMENTION_COMMENT_TYPE;
}
add_filter( 'webmention_comment_type', 'my_webmention_comment_type_callback' );
```

## Parameters

- `WEBMENTION_COMMENT_TYPE`

## Files

- [includes/functions.php:395](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/functions.php#L395)
```php
\apply_filters( 'webmention_comment_type', WEBMENTION_COMMENT_TYPE )
```



[← All Hooks](Hooks)
