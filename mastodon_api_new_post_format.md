### Generic Example

```php
add_filter(
    'mastodon_api_new_post_format',
    function ( $app_post_formats ) {
        // Your code here
        return $app_post_formats;
    }
);
```

## Parameters

- `$app_post_formats`

## Files

- [includes/class-mastodon-api.php:1717](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L1717)


[Hooks](Hooks)
