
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

`array|null` The modified status data.

## Files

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

- [includes/handler/class-status.php:954](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L954)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:1013](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L1013)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:1074](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L1074)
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

- [includes/handler/class-status.php:1137](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L1137)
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

- [includes/handler/class-status.php:1212](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L1212)
```php
apply_filters(
				'mastodon_api_status',
				null,
				$post_id,
				$args
			)
```

- [includes/class-mastodon-api.php:2959](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2959)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2983](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2983)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3007](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3007)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3031](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3031)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3062](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3062)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3092](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3092)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3186](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3186)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3218](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3218)
```php
apply_filters( 'mastodon_api_status', $status, 0, array() )
```

- [includes/class-mastodon-api.php:3242](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3242)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3295](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3295)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [tests/test-statuses-endpoint.php:219](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-statuses-endpoint.php#L219)
```php
apply_filters( 'mastodon_api_status', null, $this->friend_post, array() )
```



[Hooks](Hooks)
