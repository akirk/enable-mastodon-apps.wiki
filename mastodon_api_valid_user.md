## Auto-generated Example

```php
add_filter(
    'mastodon_api_valid_user',
    function (
        bool $false,
        $user_id
    ) {
        // Your code here
        return $false;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `$false`
- `$user_id`

## Files

- [includes/class-mastodon-api.php:3215](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3215)
```php
apply_filters( 'mastodon_api_valid_user', false, $user_id )
```



[Hooks](Hooks)
