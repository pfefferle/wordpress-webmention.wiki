## Auto-generated Example

```php
/**
 * Callback function for the 'webmention_refresh' filter.
 *
 * @param mixed $commentdata 
 * @param mixed $comment_ID 
 * @return mixed The filtered value.
 */
function my_webmention_refresh_callback( $commentdata, $comment_ID ) {
    // Your code here.
    return $commentdata;
}
add_filter( 'webmention_refresh', 'my_webmention_refresh_callback', 10, 2 );
```

## Parameters

- `$commentdata`
- `$comment_ID`

## Files

- [includes/functions.php:770](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/functions.php#L770)
```php
\apply_filters( 'webmention_refresh', $commentdata, $comment->comment_ID )
```



[← All Hooks](Hooks)
