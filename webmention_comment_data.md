
Filter Comment Data for Webmentions.

All verification functions and content generation functions are added to the comment data.

## Auto-generated Example

```php
/**
 * Filter Comment Data for Webmentions.
 * 
 * All verification functions and content generation functions are added to the comment data.
 *
 * @param array $commentdata 
 * @return array|null|\WP_Error $commentdata The Filtered Comment Array or a WP_Error object.
 */
function my_webmention_comment_data_callback( array $commentdata ) {
    // Your code here.
    return $commentdata;
}
add_filter( 'webmention_comment_data', 'my_webmention_comment_data_callback' );
```

## Parameters

- *`array`* `$commentdata`

## Returns

`array|null|\WP_Error` $commentdata The Filtered Comment Array or a WP_Error object.

## Files

- [includes/class-receiver.php:379](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/class-receiver.php#L379)
```php
\apply_filters( 'webmention_comment_data', $commentdata )
```



[← All Hooks](Hooks)
