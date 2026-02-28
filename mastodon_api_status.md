
Modify the status data.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_status',
    function (
        array $account = null,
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

## Parameters

- *`array|null`* `$account` The status data.
- *`int`* `$post_id` The object ID to get the status from.
- *`array`* `$data` Additional status data.

## Returns

`array|null` The modified status data.

## Files

- [includes/handler/class-handler.php:106](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-handler.php#L106)
```php
apply_filters( 'mastodon_api_status', null, $post->ID, array() )
```

- [includes/handler/class-status.php:432](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L432)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:489](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L489)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:546](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L546)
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

- [includes/handler/class-status.php:609](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L609)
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

- [includes/handler/class-status.php:683](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L683)
```php
apply_filters(
				'mastodon_api_status',
				null,
				$post_id,
				$args
			)
```

- [includes/handler/class-notification.php:164](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L164)
```php
apply_filters( 'mastodon_api_status', null, $post->post_parent, array() )
```

- [includes/handler/class-notification.php:168](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L168)
```php
apply_filters( 'mastodon_api_status', null, $post->post_parent, array() )
```

- [includes/handler/class-notification.php:172](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L172)
```php
apply_filters( 'mastodon_api_status', null, $post->ID, array() )
```

- [includes/handler/class-conversation.php:81](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-conversation.php#L81)
```php
apply_filters( 'mastodon_api_status', null, $last_status->ID )
```

- [includes/class-mastodon-api.php:2449](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2449)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2474](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2474)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2501](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2501)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2527](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2527)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2593](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2593)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2631](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2631)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2684](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2684)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```



[Hooks](Hooks)
