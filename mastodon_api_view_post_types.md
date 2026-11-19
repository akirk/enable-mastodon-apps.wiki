
Standard post types that the app can view.



## Example

```php
add_filter( 'mastodon_api_view_post_types', function( $view_post_types ) {
  // This will allow the app to view pages.
  return array_merge( $view_post_types, array( 'page' ) );
} );
```

## Parameters

- *`array`* `$view_post_types` The post types.

## Returns

`array` The post types.

## Files

- [includes/oauth2/class-mastodon-app-storage.php:116](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/oauth2/class-mastodon-app-storage.php#L116)
```php
apply_filters( 'mastodon_api_view_post_types', $view_post_types )
```

- [includes/class-mastodon-app.php:1019](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-app.php#L1019)
```php
apply_filters( 'mastodon_api_view_post_types', $view_post_types )
```



[Hooks](Hooks)
