## Auto-generated Example

```php
/**
 * Callback function for the 'webmention_reaction_overlay' filter.
 *
 * @param bool $true 
 * @return bool The filtered value.
 */
function my_webmention_reaction_overlay_callback( bool $true ) {
    // Your code here.
    return $true;
}
add_filter( 'webmention_reaction_overlay', 'my_webmention_reaction_overlay_callback' );
```

## Parameters

- *`bool`* `$true`

## Files

- [includes/class-comment-walker.php:54](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/class-comment-walker.php#L54)
```php
apply_filters( 'webmention_reaction_overlay', true )
```



[← All Hooks](Hooks)
