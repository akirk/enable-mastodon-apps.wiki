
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

- [includes/class-mastodon-api.php:2493](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2493)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2518](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2518)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2545](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2545)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2571](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2571)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2637](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2637)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2675](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2675)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2728](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2728)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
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
