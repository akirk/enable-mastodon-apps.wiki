## Auto-generated Example

```php
add_filter(
    'mastodon_api_account_statuses',
    function (
        $statuses,
        $request,
        $user_id
    ) {
        // Your code here
        return $statuses;
    },
    10,
    3
);
```

## Parameters

- `$statuses`
- `$request`
- `$user_id`

## Files

- [includes/class-mastodon-api.php:3628](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3628)
```php
apply_filters( 'mastodon_api_account_statuses', $statuses, $request, $user_id )
```



[Hooks](Hooks)
