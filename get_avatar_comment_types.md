
Filters the list of allowed comment types for retrieving avatars.

## Auto-generated Example

```php
/**
 * Filters the list of allowed comment types for retrieving avatars.
 *
 * @param array $array 
 * @return array The filtered value.
 */
function my_get_avatar_comment_types_callback( array array ) {
    // Your code here.
    return array;
}
add_filter( 'get_avatar_comment_types', 'my_get_avatar_comment_types_callback' );
```

## Parameters

- *`array`* `array` $types An array of content types. Default only contains 'comment'. Other variable names: `$string_list`

## Files

- [includes/functions.php:283](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/functions.php#L283)
```php
\apply_filters( 'get_avatar_comment_types', array( 'comment' ) )
```



[← All Hooks](Hooks)
