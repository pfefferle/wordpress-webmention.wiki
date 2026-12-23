
Hook to add custom content before the Webmention form added to the comment form.

## Auto-generated Example

```php
/**
 * Hook to add custom content before the Webmention form added to the comment form.
 */
function my_webmention_comment_form_template_before_callback() {
    // Your code here.
}
add_action( 'webmention_comment_form_template_before', 'my_webmention_comment_form_template_before_callback' );
```

## Files

- [templates/comment-form.php:32](https://github.com/pfefferle/wordpress-webmention/blob/main/templates/comment-form.php#L32)
```php
\do_action( 'webmention_comment_form_template_before' )
```



[← All Hooks](Hooks)
