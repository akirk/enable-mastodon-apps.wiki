## Auto-generated Example

```php
add_filter(
    'mastodon_api_status_context',
    function (
        $context,
        $context_post_id,
        string $url
    ) {
        // Your code here
        return $context;
    },
    10,
    3
);
```

## Parameters

- `$context`
- `$context_post_id`
- *`string`* `$url`

## Files

- [includes/class-mastodon-api.php:2532](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2532)
```php
apply_filters( 'mastodon_api_status_context', $context, $context_post_id, $url )
```



[Hooks](Hooks)
