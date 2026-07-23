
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

- [includes/handler/class-status.php:691](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L691)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:748](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L748)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:809](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L809)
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

- [includes/handler/class-status.php:872](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L872)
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

- [includes/handler/class-status.php:946](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L946)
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

- [includes/handler/class-conversation.php:84](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-conversation.php#L84)
```php
apply_filters( 'mastodon_api_status', null, $last_status->ID )
```

- [includes/handler/class-handler.php:114](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-handler.php#L114)
```php
apply_filters( 'mastodon_api_status', null, $post->ID, array() )
```

- [includes/class-mastodon-api.php:2799](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2799)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2823](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2823)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2847](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2847)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2871](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2871)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2902](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2902)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2932](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2932)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3012](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3012)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3044](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3044)
```php
apply_filters( 'mastodon_api_status', $status, 0, array() )
```

- [includes/class-mastodon-api.php:3068](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3068)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3121](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3121)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [tests/test-statuses-endpoint.php:107](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-statuses-endpoint.php#L107)
```php
apply_filters( 'mastodon_api_status', null, $this->friend_post, array() )
```



[Hooks](Hooks)
