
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

- [includes/class-mastodon-api.php:2829](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2829)
```php
\apply_filters( 'mastodon_api_account', null, $acct, $request, null )
```

- [includes/class-mastodon-api.php:3165](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3165)
```php
apply_filters( 'mastodon_api_account', null, get_current_user_id(), $request, null )
```

- [includes/class-mastodon-api.php:3784](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3784)
```php
\apply_filters( 'mastodon_api_account', null, $user_id, $request, null )
```

- [includes/handler/class-search.php:58](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-search.php#L58)
```php
apply_filters( 'mastodon_api_account', null, $q, null, null )
```

- [includes/handler/class-search.php:76](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-search.php#L76)
```php
apply_filters( 'mastodon_api_account', null, $user->ID, null, null )
```

- [includes/handler/class-status.php:276](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L276)
```php
apply_filters( 'mastodon_api_account', null, $post->post_author, null, $post )
```

- [includes/handler/class-relationship.php:100](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-relationship.php#L100)
```php
apply_filters( 'mastodon_api_account', null, $blog_user_id, $request, null )
```

- [includes/handler/class-conversation.php:132](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-conversation.php#L132)
```php
apply_filters( 'mastodon_api_account', null, $post->post_author, null, $post )
```

- [includes/handler/class-notification.php:233](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L233)
```php
apply_filters( 'mastodon_api_account', null, $post->post_author, null, $post )
```

- [includes/class-comment-cpt.php:253](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-comment-cpt.php#L253)
```php
apply_filters( 'mastodon_api_account', null, $comment->user_id, null, $comment )
```

- [includes/class-comment-cpt.php:255](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-comment-cpt.php#L255)
```php
apply_filters( 'mastodon_api_account', null, $comment->comment_author_url, null, $comment )
```

- [includes/class-comment-cpt.php:329](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-comment-cpt.php#L329)
```php
apply_filters( 'mastodon_api_account', null, $comment->comment_author_url, $request, null )
```

- [includes/integration/class-activitypub.php:427](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/integration/class-activitypub.php#L427)
```php
apply_filters( 'mastodon_api_account', null, $actor_post->ID, $request, null )
```

- [tests/test-accounts-endpoint.php:69](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-accounts-endpoint.php#L69)
```php
apply_filters( 'mastodon_api_account', null, $this->administrator, null, null )
```

- [tests/test-accounts-endpoint.php:81](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-accounts-endpoint.php#L81)
```php
apply_filters( 'mastodon_api_account', null, $this->administrator, null, null )
```

- [tests/test-accounts-endpoint.php:89](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-accounts-endpoint.php#L89)
```php
apply_filters( 'mastodon_api_account', null, $this->administrator, null, null )
```

- [tests/test-accounts-endpoint.php:105](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-accounts-endpoint.php#L105)
```php
apply_filters( 'mastodon_api_account', null, $this->administrator, null, null )
```

- [tests/test-accounts-endpoint.php:134](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-accounts-endpoint.php#L134)
```php
apply_filters( 'mastodon_api_account', null, $this->administrator, null, null )
```

- [tests/test-accounts-endpoint.php:202](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-accounts-endpoint.php#L202)
```php
apply_filters( 'mastodon_api_account', null, $this->administrator, null, null )
```

- [tests/test-media-attachment-meta.php:40](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-media-attachment-meta.php#L40)
```php
apply_filters( 'mastodon_api_account', null, $this->friend )
```

- [tests/test-statuses-endpoint.php:145](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-statuses-endpoint.php#L145)
```php
apply_filters( 'mastodon_api_account', null, $this->friend, null, get_post( $this->friend_post ) )
```

- [tests/test-statuses-endpoint.php:1176](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-statuses-endpoint.php#L1176)
```php
apply_filters( 'mastodon_api_account', null, $post->post_author, null, $post )
```



[Hooks](Hooks)
