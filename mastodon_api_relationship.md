
Modify the account relationship.


## Example

```php
apply_filters( 'mastodon_api_relationship', function ( $relationship, $user_id, $request ) {
     $user = get_user_by( 'ID', $user_id );

     $relationship     = new Entity\Relationship();
     $relationship->id = strval( $user->ID );

     return $relationship;
}, 10, 3 );
```

## Parameters

- *`array`* `$relationship` The account relationship.
- *`string`* `$user_id` The user ID.
- *`WP_REST_Request`* `$request` The request object.

## Returns

`Enable_Mastodon_Apps\Entity\Relationship` The relationship entity.

## Files

- [includes/class-mastodon-api.php:3489](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3489)
```php
apply_filters( 'mastodon_api_relationship', null, $user_id, $request )
```



[Hooks](Hooks)
