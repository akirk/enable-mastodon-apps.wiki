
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

- [includes/handler/class-notification.php:244](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L244)
```php
apply_filters( 'mastodon_api_status', null, $post->post_parent, array() )
```

- [includes/handler/class-notification.php:248](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L248)
```php
apply_filters( 'mastodon_api_status', null, $post->post_parent, array() )
```

- [includes/handler/class-notification.php:252](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L252)
```php
apply_filters( 'mastodon_api_status', null, $post->ID, array() )
```

- [includes/handler/class-conversation.php:84](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-conversation.php#L84)
```php
apply_filters( 'mastodon_api_status', null, $last_status->ID )
```

- [includes/handler/class-handler.php:116](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-handler.php#L116)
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

- [includes/class-mastodon-api.php:3000](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3000)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3024](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3024)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3048](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3048)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3072](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3072)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3103](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3103)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3133](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3133)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3227](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3227)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3262](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3262)
```php
apply_filters( 'mastodon_api_status', $status, 0, array() )
```

- [includes/class-mastodon-api.php:3286](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3286)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3339](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3339)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [tests/test-accounts-endpoint.php:276](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-accounts-endpoint.php#L276)
```php
apply_filters( 'mastodon_api_status', null, $this->post, array() )
```

- [tests/test-statuses-endpoint.php:251](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-statuses-endpoint.php#L251)
```php
apply_filters( 'mastodon_api_status', null, $this->friend_post, array() )
```

- [tests/test-timeline-deduplication.php:25](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-timeline-deduplication.php#L25)
```php
apply_filters( 'mastodon_api_status', null, $this->post, array() )
```

- [tests/test-timeline-deduplication.php:129](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-timeline-deduplication.php#L129)
```php
apply_filters( 'mastodon_api_status', null, $first, array() )
```



[Hooks](Hooks)
