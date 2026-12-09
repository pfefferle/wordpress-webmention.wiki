
Filters the arguments for registering a comment type.

## Auto-generated Example

```php
/**
 * Filters the arguments for registering a comment type.
 *
 * @param array  $args 
 * @param string $comment_type 
 * @return array The filtered value.
 */
function my_register_webmention_comment_type_args_callback( array $args, string $comment_type ) {
    // Your code here.
    return $args;
}
add_filter( 'register_webmention_comment_type_args', 'my_register_webmention_comment_type_args_callback', 10, 2 );
```

## Parameters

- *`array`* `$args` Array of arguments for registering a comment type.
- *`string`* `$comment_type` Comment type key.

## Files

- [includes/class-comment-type.php:99](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/class-comment-type.php#L99)
```php
\apply_filters( 'register_webmention_comment_type_args', $args, $this->name )
```



[← All Hooks](Hooks)
