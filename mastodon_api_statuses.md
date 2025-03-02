
Filter the account statuses.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_statuses',
    function (
        array $statuses = null,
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

- *`array|null`* `$statuses` Current statuses.
- *`array`* `$args` Current statuses arguments.
- *`int|null`* `$min_id` Optional minimum status ID.
- *`int|null`* `$max_id` Optional maximum status ID.

## Files

- [includes/class-mastodon-api.php:2774](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2774)
```php
apply_filters( 'mastodon_api_statuses', null, $args, $request->get_param( 'min_id' ), $request->get_param( 'max_id' ) )
```

- [includes/class-mastodon-api.php:3208](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3208)
```php
apply_filters( 'mastodon_api_statuses', null, $args, $request->get_param( 'min_id' ), $request->get_param( 'max_id' ) )
```

- [includes/class-mastodon-api.php:3238](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3238)
```php
apply_filters( 'mastodon_api_statuses', null, $args, $request->get_param( 'min_id' ), $request->get_param( 'max_id' ) )
```



[Hooks](Hooks)
