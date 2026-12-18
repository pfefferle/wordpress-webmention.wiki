## Auto-generated Example

```php
/**
 * Callback function for the 'http_headers_useragent' filter.
 *
 * @param mixed $word_press_wp_version_get_bloginfo 
 * @return mixed The filtered value.
 */
function my_http_headers_useragent_callback( $word_press_wp_version_get_bloginfo ) {
    // Your code here.
    return $word_press_wp_version_get_bloginfo;
}
add_filter( 'http_headers_useragent', 'my_http_headers_useragent_callback' );
```

## Parameters

- `$word_press_wp_version_get_bloginfo`

## Files

- [includes/class-sender.php:187](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/class-sender.php#L187)
```php
\apply_filters( 'http_headers_useragent', 'WordPress/' . $wp_version . '; ' . \get_bloginfo( 'url' ) )
```

- [includes/class-vouch.php:82](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/class-vouch.php#L82)
```php
\apply_filters( 'http_headers_useragent', 'WordPress/' . $wp_version . '; ' . \get_bloginfo( 'url' ) )
```

- [includes/class-request.php:88](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/class-request.php#L88)
```php
\apply_filters( 'http_headers_useragent', 'WordPress/' . $wp_version . '; ' . \get_bloginfo( 'url' ) )
```



[← All Hooks](Hooks)
