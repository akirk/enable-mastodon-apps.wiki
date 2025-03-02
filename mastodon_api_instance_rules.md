
Modify the instance rules returned for `/api/instance/rules` requests.


## Example

```php
add_filter( 'mastodon_api_instance_rules', function( $rules ) {
    $rules[] = 'https://example.com';

    return $rules;
} );
```

## Parameters

- *`array`* `$rules` The instance rules.

## Returns

`array` The modified instance rules.

## Files

- [includes/class-mastodon-api.php:3099](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3099)
```php
apply_filters( 'mastodon_api_instance_rules', array() )
```



[Hooks](Hooks)
