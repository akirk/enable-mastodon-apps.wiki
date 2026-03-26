
Modify the account conversations mark read.

## Auto-generated Example

```php
add_action(
    'mastodon_api_conversation_mark_read',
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

- [includes/class-mastodon-api.php:3535](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3535)
```php
do_action( 'mastodon_api_conversation_mark_read', $id, $request )
```



[Hooks](Hooks)
