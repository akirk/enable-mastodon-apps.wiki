```php
apply_filters( "mastodon_api_instance_v2", Enable_Mastodon_Apps\null $instance_data )
```

Modify the instance data returned for `/api/instance` requests.


Example:
```php
add_filter( 'mastodon_api_instance_v2', function( $instance_data ) {
    return new Entity\Instance();
} );
```

## Parameters

- *`Enable_Mastodon_Apps\null`* `$instance_data` The instance data.

## Returns

`Enable_Mastodon_Apps\Entity\Instance` The instance object.

## Files

- [includes/class-mastodon-api.php:2875](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2875)


[Hooks](Hooks)
