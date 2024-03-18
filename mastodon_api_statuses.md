```php
apply_filters( "mastodon_api_statuses", Enable_Mastodon_Apps\array|null $statuses, array $args, Enable_Mastodon_Apps\int|null $min_id, Enable_Mastodon_Apps\int|null $max_id )
```

Filter the account statuses.

## Parameters

- *`Enable_Mastodon_Apps\array|null`* `$statuses` Current statuses.
- *`array`* `$args` Current statuses arguments.
- *`Enable_Mastodon_Apps\int|null`* `$min_id` Optional minimum status ID.
- *`Enable_Mastodon_Apps\int|null`* `$max_id` Optional maximum status ID.

## Files

- [includes/class-mastodon-api.php:1928](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L1928)


[Hooks](Hooks)
