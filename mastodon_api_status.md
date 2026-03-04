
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

- [includes/class-mastodon-api.php:2455](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2455)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2480](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2480)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2507](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2507)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2533](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2533)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2599](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2599)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2637](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2637)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2690](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2690)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```



[Hooks](Hooks)
