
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

- [tests/test-statuses-endpoint.php:107](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-statuses-endpoint.php#L107)
```php
apply_filters( 'mastodon_api_status', null, $this->friend_post, array() )
```

- [includes/class-mastodon-api.php:2837](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2837)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2861](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2861)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2885](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2885)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2909](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2909)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2940](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2940)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2970](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2970)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3062](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3062)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3094](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3094)
```php
apply_filters( 'mastodon_api_status', $status, 0, array() )
```

- [includes/class-mastodon-api.php:3118](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3118)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:3171](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3171)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-handler.php:114](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-handler.php#L114)
```php
apply_filters( 'mastodon_api_status', null, $post->ID, array() )
```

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

- [includes/handler/class-conversation.php:84](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-conversation.php#L84)
```php
apply_filters( 'mastodon_api_status', null, $last_status->ID )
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



[Hooks](Hooks)
