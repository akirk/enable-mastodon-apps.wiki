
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

- [tests/test-statuses-endpoint.php:157](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-statuses-endpoint.php#L157)
```php
apply_filters( 'mastodon_api_status', null, $this->friend_post, array() )
```

- [includes/class-mastodon-api.php:2935](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2935)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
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

- [includes/class-mastodon-api.php:3038](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3038)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3068](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3068)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3160](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3160)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3192](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3192)
```php
apply_filters( 'mastodon_api_status', $status, 0, array() )
```

- [includes/class-mastodon-api.php:3216](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3216)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3269](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3269)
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

- [includes/handler/class-status.php:797](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L797)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:854](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L854)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:915](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L915)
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

- [includes/handler/class-status.php:978](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L978)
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

- [includes/handler/class-status.php:1052](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L1052)
```php
apply_filters(
				'mastodon_api_status',
				null,
				$post_id,
				$args
			)
```



[Hooks](Hooks)
