
Modify the instance rules returned for `/api/instance/rules` requests.


### Example

```php
add_filter( 'mastodon_api_instance_rules', function( $rules ) {
    $rules[] = 'https://example.com';

    return $rules;
} );
```

### Auto-generated Example

```php
add_filter(
    'mastodon_api_instance_rules',
    function ( array $rules ) {
        // Your code here
        return $rules;
    }
);
```

## Parameters

- *`array`* `$rules` The instance rules.

## Returns

`array` The modified instance rules.

## Files

- [includes/class-mastodon-api.php:2845](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2845)
```php
apply_filters( 'mastodon_api_instance_rules', array() )
```



[Hooks](Hooks)
