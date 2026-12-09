## Auto-generated Example

```php
/**
 * Callback function for the 'webmention_cite' filter.
 *
 * @param string $_small__nbsp___nbsp__cite__a_href___1_s___2_s__a___cite___small_ 
 * @return string The filtered value.
 */
function my_webmention_cite_callback( string $_small__nbsp___nbsp__cite__a_href___1_s___2_s__a___cite___small_ ) {
    // Your code here.
    return $_small__nbsp___nbsp__cite__a_href___1_s___2_s__a___cite___small_;
}
add_filter( 'webmention_cite', 'my_webmention_cite_callback' );
```

## Parameters

- *`string`* `$_small__nbsp___nbsp__cite__a_href___1_s___2_s__a___cite___small_`

## Files

- [includes/class-comment-walker.php:207](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/class-comment-walker.php#L207)
```php
\apply_filters( 'webmention_cite', '<small>&nbsp;@&nbsp;<cite><a href="%1$s">%2$s</a></cite></small>' )
```



[← All Hooks](Hooks)
