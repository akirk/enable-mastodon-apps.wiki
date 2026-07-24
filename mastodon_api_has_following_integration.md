
Filters whether another plugin owns following behavior.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_has_following_integration',
    function ( bool $has_integration ) {
        // Your code here
        return $has_integration;
    }
);
```

## Parameters

- *`bool`* `$has_integration` Whether another plugin owns following behavior.

## Files

- [includes/handler/class-relationship.php:54](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-relationship.php#L54)
```php
apply_filters( 'mastodon_api_has_following_integration', $has_integration )
```



[Hooks](Hooks)
