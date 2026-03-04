
Modify the public timelines data returned for `/api/timelines/(public)` requests.


## Example

```php
add_filter( 'mastodon_api_public_timeline', function( $statuses, $request ) {
   array_unshift( $statuses, new Entity\Status( array( 'content' => 'Hello World' ) ) );
   return $statuses;
} );
```

## Parameters

- *`Enable_Mastodon_Apps\Entity\Status[]`* `$statuses` The statuses data.
- *`WP_REST_Request`* `$request` The request object.

## Returns

`Enable_Mastodon_Apps\Entity\Status[]` The modified statuses data.

## Files

- [includes/class-mastodon-api.php:2356](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2356)
```php
\apply_filters( 'mastodon_api_public_timeline', null, $request )
```



[Hooks](Hooks)
