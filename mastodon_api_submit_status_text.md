
Allow modifying the status text before it gets posted.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_submit_status_text',
    function (
        string $status,
        WP_REST_Request $request
    ) {
        // Your code here
        return $status;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$status` The user submitted status text.
- *`WP_REST_Request`* `$request` The REST request object.

## Returns

`string` The potentially modified status text.

## Files

- [includes/class-mastodon-api.php:1970](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L1970)
```php
apply_filters( 'mastodon_api_submit_status_text', $status_text, $request )
```

- [includes/class-mastodon-api.php:2359](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2359)
```php
apply_filters( 'mastodon_api_submit_status_text', $status_text, $request )
```



[Hooks](Hooks)
