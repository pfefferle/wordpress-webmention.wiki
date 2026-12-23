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

- `$id`
- *`string`* `$url`

## Files

- [includes/functions.php:175](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/functions.php#L175)
```php
\apply_filters( 'webmention_post_id', ( $id && \is_post_publicly_viewable( $id ) ) ? $id : 0, $url )
```

- [includes/functions.php:181](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/functions.php#L181)
```php
\apply_filters( 'webmention_post_id', ( $id && \is_post_publicly_viewable( $id ) ) ? $id : 0, $url )
```

- [includes/functions.php:197](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/functions.php#L197)
```php
\apply_filters( 'webmention_post_id', ( $id && \is_post_publicly_viewable( $id ) ) ? $id : 0, $url )
```



[← All Hooks](Hooks)
