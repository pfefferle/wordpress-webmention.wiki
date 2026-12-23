## Auto-generated Example

```php
/**
 * Callback function for the 'webmention_form_text' filter.
 *
 * @param mixed $text 
 * @param mixed $post_id 
 * @return mixed The filtered value.
 */
function my_webmention_form_text_callback( $text, $post_id ) {
    // Your code here.
    return $text;
}
add_filter( 'webmention_form_text', 'my_webmention_form_text_callback', 10, 2 );
```

## Parameters

- `$text`
- `$post_id`

## Files

- [includes/functions.php:113](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/functions.php#L113)
```php
\apply_filters( 'webmention_form_text', $text, $post_id )
```



[← All Hooks](Hooks)
