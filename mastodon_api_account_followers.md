
Modify the account followers.


## Example

```php
add_filter( 'mastodon_api_account_followers', function ( $followers, $user_id, $request ) {
   $account     = new Entity\Account();
   $account->id = $user_id;

   $followers[] = $account;

   return $followers;
}, 10, 3 );
```

## Parameters

- *`Enable_Mastodon_Apps\Entity\Account[]`* `$followers` The account followers.
- *`string`* `$user_id` The user ID.
- *`WP_REST_Request`* `$request` The request object.

## Returns

`Enable_Mastodon_Apps\Entity\Account[]` The modified account followers.

## Files

- [includes/class-mastodon-api.php:2940](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2940)
```php
\apply_filters( 'mastodon_api_account_followers', array(), $user_id, $request )
```



[Hooks](Hooks)
