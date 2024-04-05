```php
add_action(
    'mastodon_api_account_unfollow',
    function (
        string ,
        Enable_Mastodon_Apps\WP_REST_Request $request
    ) {
        // Your code here
    },
    10,
    2
);
```

Unfollow the given account.

## Parameters

- *`string`* ``         $user_id The user ID.
- *`Enable_Mastodon_Apps\WP_REST_Request`* `$request` The request object.

## Files

- [includes/class-mastodon-api.php:2317](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2317)


[Hooks](Hooks)
