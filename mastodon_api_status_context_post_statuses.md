## Auto-generated Example

```php
add_filter(
    'mastodon_api_status_context_post_statuses',
    function (
        array $string_list,
        $context_post_id
    ) {
        // Your code here
        return $string_list;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$string_list`
- `$context_post_id`

## Files

- [includes/handler/class-status.php:1122](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L1122)
```php
apply_filters( 'mastodon_api_status_context_post_statuses', array( 'publish', 'private' ), $context_post_id )
```



[Hooks](Hooks)
