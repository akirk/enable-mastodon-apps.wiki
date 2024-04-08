### Auto-generated Example

```php
add_filter(
    'mastodon_api_notifications_get',
    function (
        array $array,
        $request
    ) {
        // Your code here
        return $array;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$array`
- `$request`

## Files

- [includes/class-mastodon-api.php:2455](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2455)
```php
apply_filters( 'mastodon_api_notifications_get', array(), $request )
```



[Hooks](Hooks)
