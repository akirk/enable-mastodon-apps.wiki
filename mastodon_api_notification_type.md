## Auto-generated Example

```php
add_filter(
    'mastodon_api_notification_type',
    function (
        string $mention,
        $post
    ) {
        // Your code here
        return $mention;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$mention`
- `$post`

## Files

- [includes/handler/class-notification.php:211](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L211)
```php
apply_filters( 'mastodon_api_notification_type', 'mention', $post )
```



[Hooks](Hooks)
