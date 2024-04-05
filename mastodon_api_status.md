```php
add_filter(
    'mastodon_api_status',
    function (
        Enable_Mastodon_Apps\array|null $account,
        int $post_id,
        array $data
    ) {
        // Your code here
        return $account;
    },
    10,
    3
);
```

Modify the status data.

## Parameters

- *`Enable_Mastodon_Apps\array|null`* `$account` The status data.
- *`int`* `$post_id` The object ID to get the status from.
- *`array`* `$data` Additional status data.

## Returns

`Enable_Mastodon_Apps\array|null` The modified status data.

## Files

- [includes/handler/class-handler.php:107](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-handler.php#L107)
- [includes/handler/class-handler.php:145](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-handler.php#L145)
- [includes/handler/class-notification.php:137](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L137)
- [includes/class-mastodon-api.php:1566](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L1566)
- [includes/class-mastodon-api.php:1793](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L1793)
- [includes/class-mastodon-api.php:2045](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2045)
- [includes/class-mastodon-api.php:2085](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2085)
- [includes/class-mastodon-api.php:2110](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2110)
- [includes/class-mastodon-api.php:2137](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2137)
- [includes/class-mastodon-api.php:2163](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2163)
- [includes/class-mastodon-api.php:2196](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2196)
- [includes/class-mastodon-api.php:2231](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2231)


[Hooks](Hooks)
