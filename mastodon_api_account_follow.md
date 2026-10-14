
Follow the given account.

Can also be used to update whether to show reblogs or enable notifications.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_account_follow',
    function (
        string $user_id,
        WP_REST_Request $request
    ) {
        // Your code here
        return $user_id;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$user_id` The user ID.
- *`WP_REST_Request`* `$request` The request object.

## Returns

`string|\WP_Error` The user ID, or a WP_Error if the follow could not be performed.

## Files

- [includes/class-mastodon-api.php:3401](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3401)
```php
apply_filters( 'mastodon_api_account_follow', $user_id, $request )
```



[Hooks](Hooks)
