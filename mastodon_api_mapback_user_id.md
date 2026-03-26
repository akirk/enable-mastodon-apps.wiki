
Map back a public id to the previous user id.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_mapback_user_id',
    function ( int $user_id ) {
        // Your code here
        return $user_id;
    }
);
```

## Parameters

- *`int`* `$user_id` The public user ID.

## Returns

`int` The potentially modified user ID.

## Files

- [includes/class-mastodon-api.php:2140](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2140)
```php
apply_filters( 'mastodon_api_mapback_user_id', $request->get_param( 'user_id' ) )
```



[Hooks](Hooks)
