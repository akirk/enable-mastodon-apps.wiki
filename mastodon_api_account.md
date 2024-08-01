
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

## Auto-generated Example

```php
add_filter(
    'mastodon_api_account',
    function (
        Enable_Mastodon_Apps\Entity\Account $account = null,
        int $user_id,
        WP_REST_Request $request = null,
        WP_Post $post = null
    ) {
        // Your code here
        return $account;
    },
    10,
    4
);
```

## Parameters

- *`Enable_Mastodon_Apps\Entity\Account|null`* `$account` The account data.
- *`int`* `$user_id` The requested user ID.
- *`WP_REST_Request|null`* `$request` The request object.
- *`WP_Post|null`* `$post` The post object.

## Returns

`Enable_Mastodon_Apps\Entity\Account|null` The modified account data.

## Files

- [includes/handler/class-notification.php:161](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L161)
```php
apply_filters( 'mastodon_api_account', null, $post->post_author, null, $post )
```

- [includes/handler/class-status.php:134](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L134)
```php
apply_filters( 'mastodon_api_account', null, $comment->user_id, null, $comment )
```

- [includes/handler/class-status.php:152](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L152)
```php
apply_filters( 'mastodon_api_account', null, $post->post_author, null, $post )
```

- [includes/handler/class-search.php:57](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-search.php#L57)
```php
apply_filters( 'mastodon_api_account', null, $q, null, null )
```

- [includes/handler/class-search.php:75](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-search.php#L75)
```php
apply_filters( 'mastodon_api_account', null, $user->ID, null, null )
```

- [includes/class-comment-cpt.php:229](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-comment-cpt.php#L229)
```php
apply_filters( 'mastodon_api_account', null, $comment->comment_author_url, $request, null )
```

- [includes/class-mastodon-api.php:2146](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2146)
```php
\apply_filters( 'mastodon_api_account', null, $acct, $request, null )
```

- [includes/class-mastodon-api.php:2701](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2701)
```php
\apply_filters( 'mastodon_api_account', null, $user_id, $request, null )
```



[Hooks](Hooks)
