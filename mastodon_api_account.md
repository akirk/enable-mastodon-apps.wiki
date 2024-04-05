```php
add_filter(
    'mastodon_api_account',
    function (
        Enable_Mastodon_Apps\Entity\Account|null $account,
        int $user_id,
        Enable_Mastodon_Apps\WP_REST_Request $request,
        Enable_Mastodon_Apps\WP_Post|null $post
    ) {
        // Your code here
        return $account;
    },
    10,
    4
);
```

Modify the account data returned for `/api/account/{user_id}` requests.


### Example
```php
add_filter( 'mastodon_api_account', function( $user_data, $user_id ) {
    $user = get_user_by( 'ID', $user_id );

    $account                 = new Account_Entity();
    $account->id             = strval( $user->ID );
    $account->username       = $user->user_login;
    $account->display_name   = $user->display_name;

    return $account;
}, 10, 2 );
```

## Parameters

- *`Enable_Mastodon_Apps\Entity\Account|null`* `$account` The account data.
- *`int`* `$user_id` The requested user ID.
- *`Enable_Mastodon_Apps\WP_REST_Request`* `$request` The request object.
- *`Enable_Mastodon_Apps\WP_Post|null`* `$post` The post object.

## Returns

`Enable_Mastodon_Apps\Entity\Account|null` The modified account data.

## Files

- [includes/handler/class-notification.php:136](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L136)
- [includes/handler/class-status.php:128](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L128)
- [includes/handler/class-search.php:57](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-search.php#L57)
- [includes/handler/class-search.php:75](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-search.php#L75)
- [includes/class-mastodon-api.php:1963](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L1963)
- [includes/class-mastodon-api.php:2517](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2517)


[Hooks](Hooks)
