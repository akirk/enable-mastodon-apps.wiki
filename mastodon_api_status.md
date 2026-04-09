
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

- [includes/class-mastodon-api.php:2555](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2555)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2580](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2580)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2607](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2607)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2633](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2633)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2699](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2699)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2731](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2731)
```php
apply_filters( 'mastodon_api_status', $status, 0, array() )
```

- [includes/class-mastodon-api.php:2755](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2755)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2808](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2808)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-conversation.php:81](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-conversation.php#L81)
```php
apply_filters( 'mastodon_api_status', null, $last_status->ID )
```

- [includes/handler/class-status.php:437](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L437)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:494](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L494)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:555](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L555)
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

- [includes/handler/class-status.php:618](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L618)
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

- [includes/handler/class-status.php:692](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L692)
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

- [includes/handler/class-handler.php:114](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-handler.php#L114)
```php
apply_filters( 'mastodon_api_status', null, $post->ID, array() )
```



[Hooks](Hooks)
