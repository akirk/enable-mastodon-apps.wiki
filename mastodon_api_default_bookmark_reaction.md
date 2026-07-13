## Auto-generated Example

```php
add_filter(
    'mastodon_api_default_bookmark_reaction',
    function (
        $apply_filters,
        $this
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
- `$this` Other variable names: `$ret`

## Files

- [includes/class-mastodon-app.php:168](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-app.php#L168)
```php
apply_filters( 'mastodon_api_default_bookmark_reaction', apply_filters( 'friends_bookmarks_emoji', '2b50' ), $this )
```

- [includes/class-mastodon-api.php:2701](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2701)
```php
apply_filters( 'mastodon_api_default_bookmark_reaction', apply_filters( 'friends_bookmarks_emoji', '2b50' ), null )
```



[Hooks](Hooks)
