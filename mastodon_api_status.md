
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

- [includes/handler/class-status.php:372](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L372)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:429](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L429)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/handler/class-status.php:481](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L481)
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

- [includes/handler/class-status.php:545](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L545)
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

- [includes/handler/class-status.php:569](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L569)
```php
apply_filters(
				'mastodon_api_status',
				null,
				$post_id,
				$args
			)
```

- [includes/handler/class-status.php:601](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L601)
```php
apply_filters(
				'mastodon_api_status',
				null,
				$post_id,
				$args
			)
```

- [includes/class-mastodon-api.php:2214](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2214)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2239](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2239)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2266](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2266)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2292](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2292)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2370](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2370)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2402](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2402)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```



[Hooks](Hooks)
