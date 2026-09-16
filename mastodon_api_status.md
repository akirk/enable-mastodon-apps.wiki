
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

- [tests/test-statuses-endpoint.php:219](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-statuses-endpoint.php#L219)
```php
apply_filters( 'mastodon_api_status', null, $this->friend_post, array() )
```

- [includes/class-mastodon-api.php:2937](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2937)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2961](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2961)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2985](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2985)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3009](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3009)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3040](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3040)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3070](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3070)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3164](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3164)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3196](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3196)
```php
apply_filters( 'mastodon_api_status', $status, 0, array() )
```

- [includes/class-mastodon-api.php:3220](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3220)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3273](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3273)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-conversation.php:84](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-conversation.php#L84)
```php
apply_filters( 'mastodon_api_status', null, $last_status->ID )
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

- [includes/handler/class-handler.php:114](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-handler.php#L114)
```php
apply_filters( 'mastodon_api_status', null, $post->ID, array() )
```

- [includes/handler/class-status.php:907](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L907)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:966](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L966)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:1027](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L1027)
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

- [includes/handler/class-status.php:1090](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L1090)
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

- [includes/handler/class-status.php:1165](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L1165)
```php
apply_filters(
				'mastodon_api_status',
				null,
				$post_id,
				$args
			)
```



[Hooks](Hooks)
