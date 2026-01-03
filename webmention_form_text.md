## Auto-generated Example

```php
/**
 * Callback function for the 'webmention_form_text' filter.
 *
 * @param mixed $text 
 * @return mixed The filtered value.
 */
function my_webmention_form_text_callback( $text ) {
    // Your code here.
    return $text;
}
add_filter( 'webmention_form_text', 'my_webmention_form_text_callback' );
```

## Parameters

- `$text`

## Files

- [includes/functions.php:113](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/functions.php#L113)
```php
apply_filters( 'webmention_form_text', $text )
```



[← All Hooks](Hooks)
