## Auto-generated Example

```php
add_filter(
    'mastodon_api_notifications_get',
    function (
        array $array,
        $request,
        $limit,
        $before_date,
        $after_date
    ) {
        // Your code here
        return $array;
    },
    10,
    5
);
```

## Parameters

- *`array`* `$array`
- `$request`
- `$limit`
- `$before_date`
- `$after_date`

## Files

- [includes/class-mastodon-api.php:3163](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3163)
```php
apply_filters( 'mastodon_api_notifications_get', array(), $request, $limit, $before_date, $after_date )
```



[Hooks](Hooks)
