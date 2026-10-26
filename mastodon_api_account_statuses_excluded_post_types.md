
Filter post types that should not be treated as account-owned statuses.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_account_statuses_excluded_post_types',
    function (
        array $excluded_post_types,
        WP_REST_Request $request,
        int|string $user_id
    ) {
        // Your code here
        return $excluded_post_types;
    },
    10,
    3
);
```

## Parameters

- *`array`* `$excluded_post_types` The post types to exclude.
- *`WP_REST_Request`* `$request` The current request.
- *`int|string`* `$user_id` The requested user ID.

## Files

- [includes/class-mastodon-api.php:3713](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3713)
```php
apply_filters( 'mastodon_api_account_statuses_excluded_post_types', $excluded_post_types, $request, $user_id )
```



[Hooks](Hooks)
