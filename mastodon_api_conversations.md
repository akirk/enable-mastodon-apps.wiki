
Filter the account conversations.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_conversations',
    function (
        array $conversations = null,
        int $user_id,
        int $limit = null,
        int $min_id = null,
        int $max_id = null
    ) {
        // Your code here
        return $conversations;
    },
    10,
    5
);
```

## Parameters

- *`array|null`* `$conversations` Current statuses.
- *`int`* `$user_id` The user ID.
- *`int|null`* `$limit` Optional limit.
- *`int|null`* `$min_id` Optional minimum status ID.
- *`int|null`* `$max_id` Optional maximum status ID.

## Files

- [includes/class-mastodon-api.php:3621](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3621)
```php
apply_filters( 'mastodon_api_conversations', null, get_current_user_id(), $request->get_param( 'limit' ), $request->get_param( 'min_id' ), $request->get_param( 'max_id' ) )
```



[Hooks](Hooks)
