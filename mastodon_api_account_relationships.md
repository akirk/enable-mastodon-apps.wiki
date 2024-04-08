
Modify the account relationships.


### Example

```php
apply_filters( 'mastodon_api_account_relationships', function ( $relationships, $user_ids, $request ) {
   $relationships[0]->following = true;

   return $relationships;
} );

### Auto-generated Example

```php
add_filter(
    'mastodon_api_account_relationships',
    function (
        array $relationships,
        array $user_ids,
        WP_REST_Request $request
    ) {
        // Your code here
        return $relationships;
    },
    10,
    3
);
```

## Parameters

- *`array`* `$relationships` The account relationships.
- *`array`* `$user_ids` The user IDs.
- *`WP_REST_Request`* `$request` The request object.

## Returns

`array` The modified account relationships.

## Files

- [includes/class-mastodon-api.php:2363](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2363)
```php
apply_filters( 'mastodon_api_account_relationships', $relationships, $user_ids, $request )
```



[Hooks](Hooks)
