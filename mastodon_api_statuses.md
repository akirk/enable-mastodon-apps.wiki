```php
add_filter(
    'mastodon_api_statuses',
    function (
        Enable_Mastodon_Apps\array|null $statuses,
        array $args,
        Enable_Mastodon_Apps\int|null $min_id,
        Enable_Mastodon_Apps\int|null $max_id
    ) {
        // Your code here
        return $statuses;
    },
    10,
    4
);
```

Filter the account statuses.

## Parameters

- *`Enable_Mastodon_Apps\array|null`* `$statuses` Current statuses.
- *`array`* `$args` Current statuses arguments.
- *`Enable_Mastodon_Apps\int|null`* `$min_id` Optional minimum status ID.
- *`Enable_Mastodon_Apps\int|null`* `$max_id` Optional maximum status ID.

## Files

- [includes/class-mastodon-api.php:2486](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2486)


[Hooks](Hooks)
