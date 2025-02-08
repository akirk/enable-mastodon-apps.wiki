
The default post type for posting from Mastodon apps when the configured to do so.

This only applies if the user unchekcks: Make posts through Mastodon apps appear on this WordPress


## Example

```php
add_filter( 'mastodon_api_default_post_type', function( $post_type ) {
   return 'my-own-custom-post-type';
} );
```

## Parameters

- *`string`* `$post_type` The default post type.

## Files

- [includes/class-mastodon-app.php:679](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-app.php#L679)
```php
apply_filters( 'mastodon_api_default_post_type', \Enable_Mastodon_Apps\Mastodon_API::POST_CPT )
```

- [includes/oauth2/class-mastodon-app-storage.php:110](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/oauth2/class-mastodon-app-storage.php#L110)
```php
apply_filters( 'mastodon_api_default_post_type', \Enable_Mastodon_Apps\Mastodon_API::POST_CPT )
```

- [includes/class-mastodon-admin.php:144](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-admin.php#L144)
```php
apply_filters( 'mastodon_api_default_post_type', \Enable_Mastodon_Apps\Mastodon_API::POST_CPT )
```

- [templates/settings.php:59](https://github.com/akirk/enable-mastodon-apps/blob/main/templates/settings.php#L59)
```php
apply_filters( 'mastodon_api_default_post_type', \Enable_Mastodon_Apps\Mastodon_API::POST_CPT )
```



[Hooks](Hooks)
