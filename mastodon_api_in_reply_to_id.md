
Now test that this numeric ID can be used as in_reply_to_id

## Auto-generated Example

```php
add_filter(
    'mastodon_api_in_reply_to_id',
    function (
        string $in_reply_to_id,
        WP_REST_Request $request
    ) {
        // Your code here
        return $in_reply_to_id;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$in_reply_to_id` The user submitted in_reply_to_id.
- *`WP_REST_Request`* `$request` The REST request object.

## Returns

`string` The potentially modified in_reply_to_id.

## Files

- [includes/class-mastodon-api.php:2227](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2227)
```php
apply_filters( 'mastodon_api_in_reply_to_id', $request->get_param( 'in_reply_to_id' ), $request )
```

- [includes/class-mastodon-api.php:2599](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2599)
```php
apply_filters( 'mastodon_api_in_reply_to_id', $request->get_param( 'in_reply_to_id' ), $request )
```

- [tests/test-search-endpoint.php:207](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-search-endpoint.php#L207)
```php
apply_filters( 'mastodon_api_in_reply_to_id', $numeric_id )
```

- [tests/test-search-endpoint.php:212](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-search-endpoint.php#L212)
```php
apply_filters( 'mastodon_api_in_reply_to_id', $regular_id )
```

- [tests/test-search-endpoint.php:240](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-search-endpoint.php#L240)
```php
apply_filters( 'mastodon_api_in_reply_to_id', $processed_status->id )
```



[Hooks](Hooks)
