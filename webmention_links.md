## Auto-generated Example

```php
/**
 * Callback function for the 'webmention_links' filter.
 *
 * @param mixed $urls 
 * @param mixed $post_id 
 * @return mixed The filtered value.
 */
function my_webmention_links_callback( $urls, $post_id ) {
    // Your code here.
    return $urls;
}
add_filter( 'webmention_links', 'my_webmention_links_callback', 10, 2 );
```

## Parameters

- `$urls`
- `$post_id`

## Files

- [includes/class-sender.php:293](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/class-sender.php#L293)
```php
\apply_filters( 'webmention_links', $urls, $post_id )
```



[← All Hooks](Hooks)
