
Modify the instance data returned for `/api/instance` requests.


## Example

```php
add_filter( 'mastodon_api_instance_v1', function( $instance_data ) {
    return new Entity\Instance();
} );
```

## Parameters

- *`Enable_Mastodon_Apps\Entity\Instance|null`* `$instance` The instance data.

## Returns

`Enable_Mastodon_Apps\Entity\Instance` The modified instance data.

## Files

- [includes/class-mastodon-api.php:4095](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L4095)
```php
apply_filters( 'mastodon_api_instance_v1', null )
```



[Hooks](Hooks)
