`apply_filters( "mastodon_api_relationship", array $relationship, string $user_id, Enable_Mastodon_Apps\WP_REST_Request $request )`

Modify the account relationship.


Example:
```php
apply_filters( 'mastodon_api_relationship', function ( $relationship, $user_id, $request ) {
     $user = get_user_by( 'ID', $user_id );

     $relationship     = new Entity\Relationship();
     $relationship->id = strval( $user->ID );

     return $relationship;
} );
```

## Parameters

- *`array`* `$relationship` The account relationship.
- *`string`* `$user_id` The user ID.
- *`Enable_Mastodon_Apps\WP_REST_Request`* `$request` The request object.

## Returns

`Enable_Mastodon_Apps\Entity\Relationship` The relationship entity.

## Files

- [includes/class-mastodon-api.php:2101](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2101)


[Hooks](Hooks)
