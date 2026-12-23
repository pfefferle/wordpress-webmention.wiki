
Fires when a webmention is created.

Mirrors comment_post and pingback_post.

## Auto-generated Example

```php
/**
 * Fires when a webmention is created.
 * 
 * Mirrors comment_post and pingback_post.
 *
 * @param int   $comment_ID 
 * @param array $commentdata 
 */
function my_webmention_post_callback( int $comment_ID, array $commentdata ) {
    // Your code here.
}
add_action( 'webmention_post', 'my_webmention_post_callback', 10, 2 );
```

## Parameters

- *`int`* `$comment_ID` Comment ID.
- *`array`* `$commentdata` Comment Array.

## Files

- [includes/class-receiver.php:475](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/class-receiver.php#L475)
```php
\do_action( 'webmention_post', $commentdata['comment_ID'], $commentdata )
```



[← All Hooks](Hooks)
