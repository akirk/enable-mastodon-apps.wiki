
Get a single conversation by ID.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_conversation',
    function (
        Enable_Mastodon_Apps\Entity\Conversation $conversation = null,
        int $id
    ) {
        // Your code here
        return $conversation;
    },
    10,
    2
);
```

## Parameters

- *`Enable_Mastodon_Apps\Entity\Conversation|null`* `$conversation` The conversation data.
- *`int`* `$id` The conversation ID.

## Returns

`Enable_Mastodon_Apps\Entity\Conversation|\WP_Error` The conversation data.

## Files

- [includes/class-mastodon-api.php:4127](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L4127)
```php
apply_filters( 'mastodon_api_conversation', null, $id )
```

- [includes/class-mastodon-api.php:4147](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L4147)
```php
apply_filters( 'mastodon_api_conversation', null, $id )
```



[Hooks](Hooks)
