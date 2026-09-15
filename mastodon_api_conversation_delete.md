
Delete a conversation.

## Auto-generated Example

```php
add_action(
    'mastodon_api_conversation_delete',
    function (
        int $id,
        WP_REST_Request $request
    ) {
        // Your code here
    },
    10,
    2
);
```

## Parameters

- *`int`* `$id` The conversation ID.
- *`WP_REST_Request`* `$request` The request object.

## Files

- [includes/class-mastodon-api.php:4299](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L4299)
```php
do_action( 'mastodon_api_conversation_delete', $id, $request )
```



[Hooks](Hooks)
