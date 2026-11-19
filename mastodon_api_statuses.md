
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

- [includes/class-mastodon-api.php:3706](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3706)
```php
apply_filters( 'mastodon_api_statuses', null, $args, $request->get_param( 'min_id' ), $request->get_param( 'max_id' ) )
```

- [includes/class-mastodon-api.php:4286](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L4286)
```php
apply_filters( 'mastodon_api_statuses', null, $args, $request->get_param( 'min_id' ), $request->get_param( 'max_id' ) )
```

- [includes/class-mastodon-api.php:4317](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L4317)
```php
apply_filters( 'mastodon_api_statuses', null, $args, $request->get_param( 'min_id' ), $request->get_param( 'max_id' ) )
```



[Hooks](Hooks)
