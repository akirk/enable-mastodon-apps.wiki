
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

- [includes/class-mastodon-api.php:2583](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2583)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2608](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2608)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2635](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2635)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2661](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2661)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2741](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2741)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2773](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2773)
```php
apply_filters( 'mastodon_api_status', $status, 0, array() )
```

- [includes/class-mastodon-api.php:2797](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2797)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2850](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2850)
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
