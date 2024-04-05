
Modify the instance peers returned for `/api/instance/peers` requests.


Example:
```php
add_filter( 'mastodon_api_instance_peers', function( $peers ) {
    $peers[] = 'https://example.com';

    return $peers;
} );
```

### Generic Example

```php
add_filter(
    'mastodon_api_instance_peers',
    function ( array $peers ) {
        // Your code here
        return $peers;
    }
);
```

## Parameters

- *`array`* `$peers` The instance peers.

## Returns

`array` The modified instance peers.

## Files

- [includes/class-mastodon-api.php:2815](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2815)


[Hooks](Hooks)
