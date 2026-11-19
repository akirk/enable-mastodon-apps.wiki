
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

- [includes/class-mastodon-admin.php:51](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-admin.php#L51)
```php
apply_filters( 'mastodon_api_default_post_type', \Enable_Mastodon_Apps\Mastodon_API::POST_CPT )
```

- [includes/class-mastodon-admin.php:273](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-admin.php#L273)
```php
apply_filters( 'mastodon_api_default_post_type', \Enable_Mastodon_Apps\Mastodon_API::POST_CPT )
```

- [includes/class-mastodon-admin.php:874](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-admin.php#L874)
```php
apply_filters( 'mastodon_api_default_post_type', \Enable_Mastodon_Apps\Mastodon_API::POST_CPT )
```

- [includes/oauth2/class-mastodon-app-storage.php:110](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/oauth2/class-mastodon-app-storage.php#L110)
```php
apply_filters( 'mastodon_api_default_post_type', \Enable_Mastodon_Apps\Mastodon_API::POST_CPT )
```

- [includes/class-mastodon-app.php:994](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-app.php#L994)
```php
apply_filters( 'mastodon_api_default_post_type', \Enable_Mastodon_Apps\Mastodon_API::POST_CPT )
```



[Hooks](Hooks)
