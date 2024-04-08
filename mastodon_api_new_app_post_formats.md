### Auto-generated Example

```php
add_filter(
    'mastodon_api_new_app_post_formats',
    function (
        $post_formats,
        $app_metadata
    ) {
        // Your code here
        return $post_formats;
    },
    10,
    2
);
```

## Parameters

- `$post_formats`
- `$app_metadata`

## Files

- [includes/class-mastodon-app.php:580](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-app.php#L580)
```php
apply_filters( 'mastodon_api_new_app_post_formats', $post_formats, $app_metadata )
```

- [includes/oauth2/class-mastodon-app-storage.php:105](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/oauth2/class-mastodon-app-storage.php#L105)
```php
apply_filters( 'mastodon_api_new_app_post_formats', $post_formats, $app_metadata )
```



[Hooks](Hooks)
