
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
    'mastodon_api_instance_v1',
    function ( array $ret ) {
        // Your code here
        return $ret;
    }
);
```

## Parameters

- *`array`* `$ret` The instance data.

## Returns

`array` The modified instance data.

## Files

- [includes/class-mastodon-api.php:2764](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2764)
```php
apply_filters( 'mastodon_api_instance_v1', null )
```



[Hooks](Hooks)
