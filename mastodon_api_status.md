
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

- [includes/class-mastodon-api.php:3021](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3021)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3052](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3052)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3082](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3082)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3176](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3176)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3208](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3208)
```php
apply_filters( 'mastodon_api_status', $status, 0, array() )
```

- [includes/class-mastodon-api.php:3232](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3232)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3285](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3285)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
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
