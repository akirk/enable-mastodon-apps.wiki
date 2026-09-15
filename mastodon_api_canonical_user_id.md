
Map a user id to a canonical user id.

This allows to ensure that the user id stays the same no matter of the relationship to this user.
For example, if external user information is fetched about a user and we later follow that user, the user id should stay the same.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_canonical_user_id',
    function ( int $user_id ) {
        // Your code here
        return $user_id;
    }
);
```

## Parameters

- *`int`* `$user_id` The user ID.

## Returns

`int` The potentially modified user ID.

## Files

- [includes/class-mastodon-api.php:2421](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2421)
```php
apply_filters( 'mastodon_api_canonical_user_id', $user_id )
```

- [includes/class-mastodon-api.php:2426](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2426)
```php
apply_filters( 'mastodon_api_canonical_user_id', $remote_user_id->name )
```

- [includes/class-mastodon-api.php:3864](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3864)
```php
apply_filters( 'mastodon_api_canonical_user_id', $user_id )
```



[Hooks](Hooks)
