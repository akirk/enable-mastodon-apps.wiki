
Modify the status data.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_status',
    function (
        array $account = null,
        int $post_id,
        array $data
    ) {
        // Your code here
        return $account;
    },
    10,
    3
);
```

## Parameters

- *`array|null`* `$account` The status data.
- *`int`* `$post_id` The object ID to get the status from.
- *`array`* `$data` Additional status data.

## Returns

`array|null` The modified status data.

## Files

- [includes/handler/class-handler.php:105](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-handler.php#L105)
```php
apply_filters( 'mastodon_api_status', null, $post->ID, array() )
```

- [includes/handler/class-notification.php:165](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L165)
```php
apply_filters( 'mastodon_api_status', null, $post->post_parent, array() )
```

- [includes/handler/class-notification.php:169](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L169)
```php
apply_filters( 'mastodon_api_status', null, $post->post_parent, array() )
```

- [includes/handler/class-notification.php:173](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L173)
```php
apply_filters( 'mastodon_api_status', null, $post->ID, array() )
```

- [includes/handler/class-status.php:385](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L385)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:442](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L442)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:494](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L494)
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

- [includes/handler/class-status.php:558](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L558)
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

- [includes/handler/class-status.php:633](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L633)
```php
apply_filters(
				'mastodon_api_status',
				null,
				$post_id,
				$args
			)
```

- [includes/class-mastodon-api.php:2277](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2277)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2302](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2302)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2329](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2329)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2355](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2355)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2422](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2422)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2460](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2460)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```



[Hooks](Hooks)
