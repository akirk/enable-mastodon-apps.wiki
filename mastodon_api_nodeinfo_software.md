### Generic Example

```php
add_filter(
    'mastodon_api_nodeinfo_software',
    function ( $software ) {
        // Your code here
        return $software;
    }
);
```

## Parameters

- `$software`

## Files

- [includes/class-mastodon-api.php:2648](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2648)


[Hooks](Hooks)
