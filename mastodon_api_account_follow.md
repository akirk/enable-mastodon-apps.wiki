```php
add_action(
    'mastodon_api_account_follow',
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

Follow the given account.

Can also be used to update whether to show reblogs or enable notifications.

## Parameters

- *`string`* ``         $user_id The user ID.
- *`Enable_Mastodon_Apps\WP_REST_Request`* `$request` The request object.

## Files

- [includes/class-mastodon-api.php:2297](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2297)


[Hooks](Hooks)
