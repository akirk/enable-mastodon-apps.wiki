
Modify the account relationships.


## Example

```php
add_filter( 'mastodon_api_account_relationships', function ( $relationships, $user_ids, $request ) {
   $relationships[0]->following = true;

   return $relationships;
}, 10, 3 );
```

## Parameters

- *`Enable_Mastodon_Apps\Entity\Relationship[]`* `$relationships` The account relationships.
- *`array`* `$user_ids` The user IDs.
- *`WP_REST_Request`* `$request` The request object.

## Returns

`Enable_Mastodon_Apps\Entity\Relationship[]` The modified account relationships.

## Files

- [includes/class-mastodon-api.php:3112](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3112)
```php
apply_filters( 'mastodon_api_account_relationships', $relationships, $user_ids, $request )
```



[Hooks](Hooks)
