
Filter whether the Webmention form block is added through Block Hooks.

## Auto-generated Example

```php
/**
 * Filter whether the Webmention form block is added through Block Hooks.
 *
 * @param bool $use_block_hooks 
 * @return bool The filtered value.
 */
function my_webmention_use_block_hooks_callback( bool $use_block_hooks ) {
    // Your code here.
    return $use_block_hooks;
}
add_filter( 'webmention_use_block_hooks', 'my_webmention_use_block_hooks_callback' );
```

## Parameters

- *`bool`* `$use_block_hooks` True to use Block Hooks, false to use the classic form.

## Files

- [includes/functions.php:714](https://github.com/pfefferle/wordpress-webmention/blob/main/includes/functions.php#L714)
```php
\apply_filters( 'webmention_use_block_hooks', $use_block_hooks )
```



[← All Hooks](Hooks)
