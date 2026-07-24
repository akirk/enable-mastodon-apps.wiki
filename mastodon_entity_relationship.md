## Auto-generated Example

```php
add_filter(
    'mastodon_entity_relationship',
    function (
        $relationship,
        $user_id,
        $request
    ) {
        // Your code here
        return $relationship;
    },
    10,
    3
);
```

## Parameters

- `$relationship`
- `$user_id`
- `$request`

## Files

- [includes/handler/class-relationship.php:195](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-relationship.php#L195)
```php
apply_filters( 'mastodon_entity_relationship', $relationship, $user_id, $request )
```



[Hooks](Hooks)
