
Post formats to be enabled for new apps.



## Example

```php
add_filter( 'mastodon_api_new_app_post_formats', function( $post_formats ) {
   // This will enable standard and aside post formats for new apps.
   return array( 'standard', 'aside' );
} );
```

## Parameters

- *`array`* `$post_formats` The post formats.
- `$app_metadata`

## Returns

`array` The post formats.

## Files

- [includes/class-mastodon-app.php:676](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-app.php#L676)
```php
apply_filters( 'mastodon_api_new_app_post_formats', $post_formats, $app_metadata )
```

- [includes/oauth2/class-mastodon-app-storage.php:107](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/oauth2/class-mastodon-app-storage.php#L107)
```php
apply_filters( 'mastodon_api_new_app_post_formats', $post_formats, $app_metadata )
```



[Hooks](Hooks)
