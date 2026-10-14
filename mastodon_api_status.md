
Modify the status data.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_status',
    function (
        Enable_Mastodon_Apps\Entity\Status $status = null,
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

- *`Enable_Mastodon_Apps\Entity\Status|null`* `$status` The status data.
- *`int`* `$post_id` The object ID to get the status from.
- *`array`* `$data` Additional status data.

## Returns

`Enable_Mastodon_Apps\Entity\Status|null` The modified status data.

## Files

- [includes/class-mastodon-api.php:2947](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2947)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2971](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2971)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2995](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2995)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3019](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3019)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3050](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3050)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3080](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3080)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3174](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3174)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3206](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3206)
```php
apply_filters( 'mastodon_api_status', $status, 0, array() )
```

- [includes/class-mastodon-api.php:3230](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3230)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3283](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3283)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:950](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L950)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:1009](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L1009)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:1070](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L1070)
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

- [includes/handler/class-status.php:1133](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L1133)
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

- [includes/handler/class-status.php:1208](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L1208)
```php
apply_filters(
				'mastodon_api_status',
				null,
				$post_id,
				$args
			)
```

- [includes/handler/class-conversation.php:84](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-conversation.php#L84)
```php
apply_filters( 'mastodon_api_status', null, $last_status->ID )
```

- [includes/handler/class-handler.php:114](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-handler.php#L114)
```php
apply_filters( 'mastodon_api_status', null, $post->ID, array() )
```

- [includes/handler/class-notification.php:215](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L215)
```php
apply_filters( 'mastodon_api_status', null, $post->post_parent, array() )
```

- [includes/handler/class-notification.php:219](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L219)
```php
apply_filters( 'mastodon_api_status', null, $post->post_parent, array() )
```

- [includes/handler/class-notification.php:223](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L223)
```php
apply_filters( 'mastodon_api_status', null, $post->ID, array() )
```

- [tests/test-statuses-endpoint.php:219](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-statuses-endpoint.php#L219)
```php
apply_filters( 'mastodon_api_status', null, $this->friend_post, array() )
```



[Hooks](Hooks)
