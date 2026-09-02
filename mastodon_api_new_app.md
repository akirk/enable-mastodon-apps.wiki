
Fires after a new app is created.

## Auto-generated Example

```php
add_action(
    'mastodon_api_new_app',
    function ( Enable_Mastodon_Apps\Mastodon_App $app ) {
        // Your code here
    }
);
```

## Parameters

- *`Enable_Mastodon_Apps\Mastodon_App`* `$app` The newly created app.

## Files

- [includes/class-mastodon-app.php:1019](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-app.php#L1019)
```php
do_action( 'mastodon_api_new_app', $app )
```



[Hooks](Hooks)
