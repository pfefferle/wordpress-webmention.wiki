## Auto-generated Example

```php
/**
 * Callback function for the 'separate_webmentions_from_comments' filter.
 *
 * @param mixed $get_option 
 * @return mixed The filtered value.
 */
function my_separate_webmentions_from_comments_callback( $get_option ) {
    // Your code here.
    return $get_option;
}
add_filter( 'separate_webmentions_from_comments', 'my_separate_webmentions_from_comments_callback' );
```

## Parameters

- `$get_option`

## Files

- [includes/functions.php:86](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/functions.php#L86)
```php
\apply_filters( 'separate_webmentions_from_comments', \get_option( 'webmention_separate_comment', 1 ) )
```



[← All Hooks](Hooks)
