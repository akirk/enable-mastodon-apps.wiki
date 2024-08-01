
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

- [includes/handler/class-handler.php:106](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-handler.php#L106)
```php
apply_filters( 'mastodon_api_status', null, $post->ID, array() )
```

- [includes/handler/class-notification.php:162](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L162)
```php
apply_filters( 'mastodon_api_status', null, $post->ID, array() )
```

- [includes/handler/class-status.php:357](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L357)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:414](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L414)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:476](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L476)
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

- [includes/handler/class-status.php:551](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L551)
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

- [includes/handler/class-status.php:575](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L575)
```php
apply_filters(
				'mastodon_api_status',
				null,
				$post_id,
				$args
			)
```

- [includes/handler/class-status.php:607](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L607)
```php
apply_filters(
				'mastodon_api_status',
				null,
				$post_id,
				$args
			)
```

- [includes/class-mastodon-api.php:2208](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2208)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2233](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2233)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2260](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2260)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2286](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2286)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2364](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2364)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2396](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2396)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```



[Hooks](Hooks)
