
Filters the CSS class name used to prevent sending Webmentions for a link.

## Auto-generated Example

```php
/**
 * Filters the CSS class name used to prevent sending Webmentions for a link.
 *
 * @param string $string 
 * @return string The filtered value.
 */
function my_webmention_nomention_class_callback( string string ) {
    // Your code here.
    return string;
}
add_filter( 'webmention_nomention_class', 'my_webmention_nomention_class_callback' );
```

## Parameters

- *`string`* `string` $nomention_class The CSS class name. Default 'nomention'. Other variable names: `$nomention`

## Files

- [includes/functions.php:351](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/functions.php#L351)
```php
\apply_filters( 'webmention_nomention_class', 'nomention' )
```



[← All Hooks](Hooks)
