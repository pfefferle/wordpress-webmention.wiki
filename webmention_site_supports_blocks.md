
Allow plugins to disable block editor support,
thus disabling blocks registered by the Webmentions plugin.

## Auto-generated Example

```php
/**
 * Allow plugins to disable block editor support,
 * thus disabling blocks registered by the Webmentions plugin.
 *
 * @param Webmention\boolean $supports_blocks 
 * @return Webmention\boolean The filtered value.
 */
function my_webmention_site_supports_blocks_callback( Webmention\boolean $supports_blocks ) {
    // Your code here.
    return $supports_blocks;
}
add_filter( 'webmention_site_supports_blocks', 'my_webmention_site_supports_blocks_callback' );
```

## Parameters

- *`Webmention\boolean`* `$supports_blocks` True if the site supports the block editor, false otherwise.

## Files

- [includes/functions.php:842](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/functions.php#L842)
```php
\apply_filters( 'webmention_site_supports_blocks', $return )
```



[← All Hooks](Hooks)
