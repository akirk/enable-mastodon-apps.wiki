## Auto-generated Example

```php
add_filter(
    'mastodon_api_default_favourite_reaction',
    function (
        $apply_filters,
        $ret
    ) {
        // Your code here
        return $apply_filters;
    },
    10,
    2
);
```

## Parameters

- `$apply_filters`
- `$ret` Other variable names: `$this`

## Files

- [includes/class-mastodon-api.php:2886](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2886)
```php
apply_filters( 'mastodon_api_default_favourite_reaction', apply_filters( 'friends_favourites_emoji', '2764' ), null )
```

- [includes/class-mastodon-app.php:167](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-app.php#L167)
```php
apply_filters( 'mastodon_api_default_favourite_reaction', apply_filters( 'friends_favourites_emoji', '2764' ), $this )
```



[Hooks](Hooks)
