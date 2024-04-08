
Modify the instance extended_description returned for `/api/instance/extended_description` requests.


### Example

```php
add_filter( 'mastodon_api_instance_extended_description', function( $description ) {
    return new Entity\Extended_Description();
} );
```

## Parameters

- *`Enable_Mastodon_Apps\null`* `$extended_description` The instance extended_description.

## Returns

`Enable_Mastodon_Apps\Entity\Extended_Description` The extended description of this server.

## Files

- [includes/class-mastodon-api.php:2897](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2897)
```php
apply_filters( 'mastodon_api_instance_extended_description', null )
```



[Hooks](Hooks)
