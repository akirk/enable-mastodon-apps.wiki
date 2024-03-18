`apply_filters( "mastodon_api_account", Enable_Mastodon_Apps\Entity\Account|null $account, int $user_id, Enable_Mastodon_Apps\WP_REST_Request $request )`

Modify the account data returned for `/api/account/{user_id}` requests.


Example:
```php
add_filter( 'mastodon_api_account', function( $user_data, $user_id ) {
    $user = get_user_by( 'ID', $user_id );

    $account                 = new Account_Entity();
    $account->id             = strval( $user->ID );
    $account->username       = $user->user_login;
    $account->display_name   = $user->display_name;

    return $account;
} );
```

## Parameters

- *`Enable_Mastodon_Apps\Entity\Account|null`* `$account` The account data.
- *`int`* `$user_id` The requested user ID.
- *`Enable_Mastodon_Apps\WP_REST_Request`* `$request` The request object.

## Returns

`Enable_Mastodon_Apps\Entity\Account|null` The modified account data.

## Files

- [includes/class-mastodon-api.php:2197](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2197)


[Hooks](Hooks)
