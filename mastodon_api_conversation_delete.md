
Modify the account conversations delete.

## Auto-generated Example

```php
add_action(
    'mastodon_api_conversation_delete',
    function (
        array $conversations,
        int $user_id,
        WP_REST_Request $request
    ) {
        // Your code here
    },
    10,
    3
);
```

## Parameters

- *`array`* `$conversations` The account conversations.
- *`int`* `$user_id` The user ID.
- *`WP_REST_Request`* `$request` The request object.

## Files

- [includes/class-mastodon-api.php:3517](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3517)
```php
do_action( 'mastodon_api_conversation_delete', $id, $request )
```



[Hooks](Hooks)
