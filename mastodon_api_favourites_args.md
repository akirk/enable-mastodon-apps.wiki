
Modify the arguments for the favourites API request.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_favourites_args',
    function (
        array $args,
        int $user_id,
        int $limit
    ) {
        // Your code here
        return $args;
    },
    10,
    3
);
```

## Parameters

- *`array`* `$args` The arguments.
- *`int`* `$user_id` The user ID.
- *`int`* `$limit` The number of statuses to return.

## Returns

`array` The modified arguments.

## Files

- [includes/class-mastodon-api.php:3626](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3626)
```php
apply_filters( 'mastodon_api_favourites_args', array(), get_current_user_id(), $request->get_param( 'limit' ) )
```



[Hooks](Hooks)
