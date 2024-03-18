```php
apply_filters( "mastodon_api_instance_peers", array $peers )
```

Modify the instance peers returned for `/api/instance/peers` requests.


Example:
```php
add_filter( 'mastodon_api_instance_peers', function( $peers ) {
    $peers[] = 'https://example.com';

    return $peers;
} );
```

## Parameters

- *`array`* `$peers` The instance peers.

## Returns

`array` The modified instance peers.

## Files

- [includes/class-mastodon-api.php:2905](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2905)


[Hooks](Hooks)
