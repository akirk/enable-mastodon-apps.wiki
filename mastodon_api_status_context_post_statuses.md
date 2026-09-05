## Auto-generated Example

```php
add_filter(
    'mastodon_api_status_context_post_statuses',
    function (
        string $any,
        $context_post_id
    ) {
        // Your code here
        return $any;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$any`
- `$context_post_id`

## Files

- [includes/handler/class-status.php:1008](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L1008)
```php
apply_filters( 'mastodon_api_status_context_post_statuses', 'any', $context_post_id )
```



[Hooks](Hooks)
