## Auto-generated Example

```php
add_filter(
    'mastodon_api_favourite_reaction',
    function (
        $reaction,
        $current_app
    ) {
        // Your code here
        return $reaction;
    },
    10,
    2
);
```

## Parameters

- `$reaction`
- `$current_app`

## Files

- [includes/class-mastodon-api.php:2895](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2895)
```php
apply_filters( 'mastodon_api_favourite_reaction', $reaction, Mastodon_App::get_current_app() )
```



[Hooks](Hooks)
