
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

- [includes/class-mastodon-api.php:2941](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2941)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2965](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2965)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2989](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2989)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3013](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3013)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3044](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3044)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3074](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3074)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3168](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3168)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3200](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3200)
```php
apply_filters( 'mastodon_api_status', $status, 0, array() )
```

- [includes/class-mastodon-api.php:3224](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3224)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3277](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3277)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:908](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L908)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:967](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L967)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:1028](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L1028)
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

- [includes/handler/class-status.php:1091](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L1091)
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

- [includes/handler/class-status.php:1166](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L1166)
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
