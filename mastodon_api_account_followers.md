
Modify the account followers.


### Example

```php
apply_filters( 'mastodon_api_account_followers', function ( $followers, $user_id, $request ) {
   $account     = new Entity\Account();
   $account->id = $user_id

   $followers[] = $account;

   return $followers;
} );

### Auto-generated Example

```php
add_filter(
    'mastodon_api_account_followers',
    function (
        array $followers,
        string $user_id,
        WP_REST_Request $request
    ) {
        // Your code here
        return $followers;
    },
    10,
    3
);
```

## Parameters

- *`array`* `$followers` The account followers.
- *`string`* `$user_id` The user ID.
- *`WP_REST_Request`* `$request` The request object.

## Returns

`array` The modified account followers.

## Files

- [includes/class-mastodon-api.php:2267](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2267)
```php
apply_filters( 'mastodon_api_account_followers', array(), $user_id, $request )
```



[Hooks](Hooks)
