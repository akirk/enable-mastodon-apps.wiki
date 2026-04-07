
Modify the status data.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_status',
    function (
        array $status = null,
        int $post_id,
        array $data
    ) {
        // Your code here
        return $status;
    },
    10,
    3
);
```

## Parameters

- *`array|null`* `$status` The status data.
- *`int`* `$post_id` The object ID to get the status from.
- *`array`* `$data` Additional status data.

## Returns

`array|null` The modified status data.

## Files

- [includes/class-mastodon-api.php:2509](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2509)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2534](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2534)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2561](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2561)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2587](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2587)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2653](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2653)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2691](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2691)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2744](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2744)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:436](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L436)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:493](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L493)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:554](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L554)
```php
apply_filters(
			'mastodon_api_status',
			null,
			$in_reply_to_id,
			array(
				'comment' => get_comment( $comment_id ),
			)
		)
```

- [includes/handler/class-status.php:617](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L617)
```php
apply_filters(
			'mastodon_api_status',
			null,
			$in_reply_to_id,
			array(
				'comment' => get_comment( $comment_id ),
			)
		)
```

- [includes/handler/class-status.php:691](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L691)
```php
apply_filters(
				'mastodon_api_status',
				null,
				$post_id,
				$args
			)
```

- [includes/handler/class-handler.php:106](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-handler.php#L106)
```php
apply_filters( 'mastodon_api_status', null, $post->ID, array() )
```

- [includes/handler/class-notification.php:167](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L167)
```php
apply_filters( 'mastodon_api_status', null, $post->post_parent, array() )
```

- [includes/handler/class-notification.php:171](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L171)
```php
apply_filters( 'mastodon_api_status', null, $post->post_parent, array() )
```

- [includes/handler/class-notification.php:175](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L175)
```php
apply_filters( 'mastodon_api_status', null, $post->ID, array() )
```

- [includes/handler/class-conversation.php:81](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-conversation.php#L81)
```php
apply_filters( 'mastodon_api_status', null, $last_status->ID )
```



[Hooks](Hooks)
