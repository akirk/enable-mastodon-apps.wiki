
Modify the instance domain_blocks returned for `/api/instance/domain_blocks` requests.


### Example

```php
add_filter( 'mastodon_api_instance_domain_blocks', function( $domain_blocks ) {
    $domain_blocks[] = new Entity\Domain_Block();

    return $domain_blocks;
} );
```

### Auto-generated Example

```php
add_filter(
    'mastodon_api_instance_domain_blocks',
    function ( array $domain_blocks ) {
        // Your code here
        return $domain_blocks;
    }
);
```

## Parameters

- *`array`* `$domain_blocks` The instance domain_blocks.

## Returns

`Enable_Mastodon_Apps\Entity\Domain_Block[]` The list of blocked domains.

## Files

- [includes/class-mastodon-api.php:2872](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2872)
```php
apply_filters( 'mastodon_api_instance_domain_blocks', array() )
```



[Hooks](Hooks)
