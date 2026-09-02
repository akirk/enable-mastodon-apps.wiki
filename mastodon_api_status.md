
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

- [tests/test-statuses-endpoint.php:108](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-statuses-endpoint.php#L108)
```php
apply_filters( 'mastodon_api_status', null, $this->friend_post, array() )
```

- [includes/class-mastodon-api.php:2925](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2925)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2949](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2949)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2973](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2973)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2997](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2997)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3028](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3028)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3058](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3058)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3150](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3150)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3182](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3182)
```php
apply_filters( 'mastodon_api_status', $status, 0, array() )
```

- [includes/class-mastodon-api.php:3206](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3206)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3259](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3259)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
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

- [includes/handler/class-conversation.php:84](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-conversation.php#L84)
```php
apply_filters( 'mastodon_api_status', null, $last_status->ID )
```

- [includes/handler/class-handler.php:114](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-handler.php#L114)
```php
apply_filters( 'mastodon_api_status', null, $post->ID, array() )
```

- [includes/handler/class-status.php:709](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L709)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:766](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L766)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:827](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L827)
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

- [includes/handler/class-status.php:890](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L890)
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

- [includes/handler/class-status.php:964](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L964)
```php
apply_filters(
				'mastodon_api_status',
				null,
				$post_id,
				$args
			)
```



[Hooks](Hooks)
