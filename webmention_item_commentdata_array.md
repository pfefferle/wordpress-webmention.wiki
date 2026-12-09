## Auto-generated Example

```php
/**
 * Callback function for the 'webmention_item_commentdata_array' filter.
 *
 * @param mixed $comment 
 * @param mixed $this 
 * @return mixed The filtered value.
 */
function my_webmention_item_commentdata_array_callback( $comment, $this ) {
    // Your code here.
    return $comment;
}
add_filter( 'webmention_item_commentdata_array', 'my_webmention_item_commentdata_array_callback', 10, 2 );
```

## Parameters

- `$comment`
- `$this`

## Files

- [includes/entity/class-item.php:573](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/entity/class-item.php#L573)
```php
\apply_filters( 'webmention_item_commentdata_array', $comment, $this )
```



[← All Hooks](Hooks)
