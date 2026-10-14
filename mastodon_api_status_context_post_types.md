## Auto-generated Example

```php
add_filter(
    'mastodon_api_status_context_post_types',
    function (
        $post_types,
        $context_post_id
    ) {
        // Your code here
        return $post_types;
    },
    10,
    2
);
```

## Parameters

- `$post_types`
- `$context_post_id`

## Files

- [includes/handler/class-status.php:1120](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L1120)
```php
apply_filters( 'mastodon_api_status_context_post_types', $post_types, $context_post_id )
```



[Hooks](Hooks)
