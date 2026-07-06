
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

- [includes/handler/class-conversation.php:84](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-conversation.php#L84)
```php
apply_filters( 'mastodon_api_status', null, $last_status->ID )
```

- [includes/handler/class-status.php:473](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L473)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:530](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L530)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:591](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L591)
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

- [includes/handler/class-status.php:654](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L654)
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

- [includes/handler/class-status.php:728](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L728)
```php
apply_filters(
				'mastodon_api_status',
				null,
				$post_id,
				$args
			)
```

- [includes/class-mastodon-api.php:2722](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2722)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2746](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2746)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2770](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2770)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2794](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2794)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2821](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2821)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2847](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2847)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2927](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2927)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2959](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2959)
```php
apply_filters( 'mastodon_api_status', $status, 0, array() )
```

- [includes/class-mastodon-api.php:2983](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2983)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3036](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3036)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [tests/test-statuses-endpoint.php:81](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-statuses-endpoint.php#L81)
```php
apply_filters( 'mastodon_api_status', null, $this->friend_post, array() )
```



[Hooks](Hooks)
