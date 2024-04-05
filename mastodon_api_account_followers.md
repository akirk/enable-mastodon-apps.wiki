```php
add_filter(
    'mastodon_api_account_followers',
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

- *`array`* ``          $followers The account followers.
- *`string`* ``         $user_id   The user ID.
- *`Enable_Mastodon_Apps\WP_REST_Request`* `$request`   The request object.

## Returns

`array` The modified account followers.

## Files

- [includes/class-mastodon-api.php:2264](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2264)


[Hooks](Hooks)
