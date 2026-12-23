## Auto-generated Example

```php
/**
 * Callback function for the 'webmention_post_id' filter.
 *
 * @param mixed $id 
 * @param string $url 
 * @return mixed The filtered value.
 */
function my_webmention_post_id_callback( $id, string $url ) {
    // Your code here.
    return $id;
}
add_filter( 'webmention_post_id', 'my_webmention_post_id_callback', 10, 2 );
```

## Parameters

- `$id` Other variable names: `$get_option`
- *`string`* `$url`

## Files

- [includes/functions.php:175](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/functions.php#L175)
```php
\apply_filters( 'webmention_post_id', $id, $url )
```

- [includes/functions.php:179](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/functions.php#L179)
```php
\apply_filters( 'webmention_post_id', \get_option( 'webmention_home_mentions' ), $url )
```

- [includes/functions.php:195](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/functions.php#L195)
```php
\apply_filters( 'webmention_post_id', $id, $url )
```



[← All Hooks](Hooks)
