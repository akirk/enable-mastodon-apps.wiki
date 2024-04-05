
Modify the account relationships.


Example:
```php
apply_filters( 'mastodon_api_account_relationships', function ( $relationships, $user_ids, $request ) {
   $relationships[0]->following = true;

   return $relationships;
} );

### Generic Example

```php
add_filter(
    'mastodon_api_account_relationships',
    function (
        array ,
        array ,
        WP_REST_Request $request
    ) {
        // Your code here
        return $request;
    },
    10,
    3
);
```

## Parameters

- *`array`* ``          $relationships The account relationships.
- *`array`* ``          $user_ids      The user IDs.
- *`WP_REST_Request`* `$request`       The request object.

## Returns

`array` The modified account relationships.

## Files

- [includes/class-mastodon-api.php:2360](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2360)


[Hooks](Hooks)
