## Auto-generated Example

```php
add_filter(
    'mastodon_api_default_bookmark_reaction',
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

- [includes/class-mastodon-api.php:2888](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2888)
```php
apply_filters( 'mastodon_api_default_bookmark_reaction', apply_filters( 'friends_bookmarks_emoji', '2b50' ), null )
```

- [includes/class-mastodon-app.php:176](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-app.php#L176)
```php
apply_filters( 'mastodon_api_default_bookmark_reaction', apply_filters( 'friends_bookmarks_emoji', '2b50' ), $this )
```



[Hooks](Hooks)
