
Modify the account following.


## Example

```php
add_filter( 'mastodon_api_account_following', function ( $following, $user_id, $request ) {
   $account     = new Entity\Account();
   $account->id = $user_id;

   $following[] = $account;

   return $following;
}, 10, 3 );
```

## Parameters

- *`Enable_Mastodon_Apps\Entity\Account[]`* `$following` The account following.
- *`string`* `$user_id` The user ID.
- *`WP_REST_Request`* `$request` The request object.

## Returns

`Enable_Mastodon_Apps\Entity\Account[]` The modified account following.

## Files

- [includes/class-mastodon-api.php:3326](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3326)
```php
\apply_filters( 'mastodon_api_account_following', array(), $user_id, $request )
```



[Hooks](Hooks)
