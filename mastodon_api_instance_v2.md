
Modify the instance data returned for `/api/instance` requests.


### Example

```php
add_filter( 'mastodon_api_instance_v2', function( $instance_data ) {
    return new Entity\Instance();
} );
```

### Auto-generated Example

```php
add_filter(
    'mastodon_api_instance_v2',
    function ( Enable_Mastodon_Apps\null $instance_data ) {
        // Your code here
        return $instance_data;
    }
);
```

## Parameters

- *`Enable_Mastodon_Apps\null`* `$instance_data` The instance data.

## Returns

`Enable_Mastodon_Apps\Entity\Instance` The instance object.

## Files

- [includes/class-mastodon-api.php:2788](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2788)
```php
apply_filters( 'mastodon_api_instance_v2', null )
```



[Hooks](Hooks)
