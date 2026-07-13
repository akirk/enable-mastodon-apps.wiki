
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

- [includes/handler/class-status.php:594](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L594)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:651](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L651)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:712](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L712)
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

- [includes/handler/class-status.php:775](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L775)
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

- [includes/handler/class-status.php:849](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L849)
```php
apply_filters(
				'mastodon_api_status',
				null,
				$post_id,
				$args
			)
```

- [includes/class-mastodon-api.php:2760](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2760)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2784](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2784)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2808](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2808)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2832](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2832)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2863](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2863)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2893](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2893)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2973](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2973)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3005](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3005)
```php
apply_filters( 'mastodon_api_status', $status, 0, array() )
```

- [includes/class-mastodon-api.php:3029](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3029)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3082](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3082)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [tests/test-statuses-endpoint.php:81](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-statuses-endpoint.php#L81)
```php
apply_filters( 'mastodon_api_status', null, $this->friend_post, array() )
```



[Hooks](Hooks)
