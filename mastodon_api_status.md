
Modify the status data.

### Auto-generated Example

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

- [includes/handler/class-handler.php:107](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-handler.php#L107)
```php
apply_filters( 'mastodon_api_status', null, $post->ID, array() )
```

- [includes/handler/class-handler.php:140](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-handler.php#L140)
```php
apply_filters(
					'mastodon_api_status',
					null,
					$post_id,
					array(
						'in_reply_to_id' => $comment->comment_post_ID,
					)
				)
```

- [includes/handler/class-notification.php:137](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L137)
```php
apply_filters( 'mastodon_api_status', null, $post->ID, array() )
```

- [includes/class-mastodon-api.php:1566](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L1566)
```php
apply_filters(
			'mastodon_api_status',
			null,
			$post->ID,
			array(
				'in_reply_to_id' => $comment->comment_post_ID,
			)
		)
```

- [includes/class-mastodon-api.php:1796](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L1796)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2048](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2048)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2088](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2088)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2113](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2113)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2140](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2140)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2166](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2166)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2199](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2199)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```

- [includes/class-mastodon-api.php:2234](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2234)
```php
apply_filters( 'mastodon_api_status', null, $post_id, array() )
```



[Hooks](Hooks)
