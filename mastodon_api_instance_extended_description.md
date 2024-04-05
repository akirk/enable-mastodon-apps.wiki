
Modify the instance extended_description returned for `/api/instance/extended_description` requests.


Example:
```php
add_filter( 'mastodon_api_instance_extended_description', function( $description ) {
    return new Entity\Extended_Description();
} );
```

### Generic Example

```php
add_filter(
    'mastodon_api_instance_extended_description',
    function ( Enable_Mastodon_Apps\null $extended_description ) {
        // Your code here
        return $extended_description;
    }
);
```

## Parameters

- *`Enable_Mastodon_Apps\null`* `$extended_description` The instance extended_description.

## Returns

`Enable_Mastodon_Apps\Entity\Extended_Description` The extended description of this server.

## Files

- [includes/class-mastodon-api.php:2894](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2894)


[Hooks](Hooks)
