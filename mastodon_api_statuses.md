
Filter the account statuses.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_statuses',
    function (
        WP_REST_Response $statuses = null,
        array $args,
        int $min_id = null,
        int $max_id = null
    ) {
        // Your code here
        return $statuses;
    },
    10,
    4
);
```

## Parameters

- *`WP_REST_Response|null`* `$statuses` Current statuses.
- *`array`* `$args` Current statuses arguments.
- *`int|null`* `$min_id` Optional minimum status ID.
- *`int|null`* `$max_id` Optional maximum status ID.

## Returns

`WP_REST_Response` The statuses as a REST response.

## Files

- [includes/class-mastodon-api.php:3207](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3207)
```php
apply_filters( 'mastodon_api_statuses', null, $args, $request->get_param( 'min_id' ), $request->get_param( 'max_id' ) )
```

- [includes/class-mastodon-api.php:3687](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3687)
```php
apply_filters( 'mastodon_api_statuses', null, $args, $request->get_param( 'min_id' ), $request->get_param( 'max_id' ) )
```

- [includes/class-mastodon-api.php:3718](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3718)
```php
apply_filters( 'mastodon_api_statuses', null, $args, $request->get_param( 'min_id' ), $request->get_param( 'max_id' ) )
```



[Hooks](Hooks)
