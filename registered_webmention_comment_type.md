
Fires after a Webmention comment type is registered.

## Auto-generated Example

```php
/**
 * Fires after a Webmention comment type is registered.
 *
 * @param string                  $comment_type 
 * @param Webmention\Comment_Type $comment_type_object 
 */
function my_registered_webmention_comment_type_callback( string $comment_type, Webmention\Comment_Type $comment_type_object ) {
    // Your code here.
}
add_action( 'registered_webmention_comment_type', 'my_registered_webmention_comment_type_callback', 10, 2 );
```

## Parameters

- *`string`* `$comment_type` Comment type.
- *`Webmention\Comment_Type`* `$comment_type_object` Arguments used to register the comment type.

## Files

- [includes/functions.php:31](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/functions.php#L31)
```php
\do_action( 'registered_webmention_comment_type', $comment_type, $comment_type_object )
```



[← All Hooks](Hooks)
