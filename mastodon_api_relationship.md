```php
add_filter(
    'mastodon_api_relationship',
    function (
        array ,
        string ,
        Enable_Mastodon_Apps\WP_REST_Request $request
    ) {
        // Your code here
        return $request;
    },
    10,
    3
);
```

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

- *`array`* ``          $relationship The account relationship.
- *`string`* ``         $user_id      The user ID.
- *`Enable_Mastodon_Apps\WP_REST_Request`* `$request`      The request object.

## Returns

`Enable_Mastodon_Apps\Entity\Relationship` The relationship entity.

## Files

- [includes/class-mastodon-api.php:2400](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2400)


[Hooks](Hooks)
