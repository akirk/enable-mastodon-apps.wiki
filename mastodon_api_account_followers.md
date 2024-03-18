`apply_filters( "mastodon_api_account_followers", array $followers, string $user_id, Enable_Mastodon_Apps\WP_REST_Request $request )`

Modify the account followers.


Example:
```php
apply_filters( 'mastodon_api_account_followers', function ( $followers, $user_id, $request ) {
   $account     = new Entity\Account();
   $account->id = $user_id

   $followers[] = $account;

   return $followers;
} );

## Parameters

- *`array`* `$followers` The account followers.
- *`string`* `$user_id` The user ID.
- *`Enable_Mastodon_Apps\WP_REST_Request`* `$request` The request object.

## Returns

`array` The modified account followers.

## Files

- [includes/class-mastodon-api.php:1965](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L1965)


[Hooks](Hooks)
