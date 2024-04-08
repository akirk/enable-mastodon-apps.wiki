
Unfollow the given account.

### Auto-generated Example

```php
add_action(
    'mastodon_api_account_unfollow',
    function (
        string $user_id,
        WP_REST_Request $request
    ) {
        // Your code here
    },
    10,
    2
);
```

## Parameters

- *`string`* `$user_id` The user ID.
- *`WP_REST_Request`* `$request` The request object.

## Files

- [includes/class-mastodon-api.php:2320](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2320)
```php
do_action( 'mastodon_api_account_unfollow', $user_id, $request )
```



[Hooks](Hooks)
