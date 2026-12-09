## Auto-generated Example

```php
/**
 * Callback function for the 'webmention_comment_metadata' action.
 *
 * @param mixed $comment 
 */
function my_webmention_comment_metadata_callback( $comment ) {
    // Your code here.
}
add_action( 'webmention_comment_metadata', 'my_webmention_comment_metadata_callback' );
```

## Parameters

- `$comment`

## Files

- [includes/class-comment-walker.php:256](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/class-comment-walker.php#L256)
```php
\do_action( 'webmention_comment_metadata', $comment )
```



[← All Hooks](Hooks)
