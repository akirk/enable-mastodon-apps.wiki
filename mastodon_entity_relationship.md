
Modify account relationship.

### Auto-generated Example

```php
add_filter(
    'mastodon_entity_relationship',
    function (
        Enable_Mastodon_Apps\Relationship_Entity $relationship,
        string $user_id,
        WP_REST_Request $request
    ) {
        // Your code here
        return $relationship;
    },
    10,
    3
);
```

## Parameters

- *`Enable_Mastodon_Apps\Relationship_Entity`* `$relationship` The account relationship.
- *`string`* `$user_id` The user ID.
- *`WP_REST_Request`* `$request` The request object.

## Returns

`Enable_Mastodon_Apps\Relationship_Entity` The modified account relationship.

## Files

- [includes/handler/class-relationship.php:64](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-relationship.php#L64)
```php
apply_filters( 'mastodon_entity_relationship', $relationship, $user_id, $request )
```



[Hooks](Hooks)
