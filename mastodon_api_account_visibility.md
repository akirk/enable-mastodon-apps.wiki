### Auto-generated Example

```php
add_filter(
    'mastodon_api_account_visibility',
    function (
        string $public,
        $current_user
    ) {
        // Your code here
        return $public;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$public`
- `$current_user`

## Files

- [includes/class-mastodon-api.php:2461](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2461)
```php
apply_filters( 'mastodon_api_account_visibility', 'public', wp_get_current_user() )
```



[Hooks](Hooks)
