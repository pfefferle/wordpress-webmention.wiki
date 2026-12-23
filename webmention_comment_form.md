
Filter the template used to render the Webmention form.

## Auto-generated Example

```php
/**
 * Filter the template used to render the Webmention form.
 *
 * @param string $template 
 * @return string The filtered value.
 */
function my_webmention_comment_form_callback( string $template ) {
    // Your code here.
    return $template;
}
add_filter( 'webmention_comment_form', 'my_webmention_comment_form_callback' );
```

## Parameters

- *`string`* `$template` The template path.

## Files

- [includes/functions.php:724](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/functions.php#L724)
```php
\apply_filters( 'webmention_comment_form', WEBMENTION_PLUGIN_DIR . 'templates/comment-form.php' )
```



[← All Hooks](Hooks)
