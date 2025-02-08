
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

- [includes/handler/class-notification.php:162](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L162)
```php
apply_filters( 'mastodon_api_status', null, $post->ID, array() )
```

- [includes/handler/class-status.php:373](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L373)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:430](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L430)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:482](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L482)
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

- [includes/handler/class-status.php:546](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L546)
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

- [includes/handler/class-status.php:570](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L570)
```php
apply_filters(
				'mastodon_api_status',
				null,
				$post_id,
				$args
			)
```

- [includes/handler/class-status.php:602](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L602)
```php
apply_filters(
				'mastodon_api_status',
				null,
				$post_id,
				$args
			)
```

- [includes/class-mastodon-api.php:2258](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2258)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2283](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2283)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2310](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2310)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2336](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2336)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2414](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2414)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2446](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2446)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```



[Hooks](Hooks)
