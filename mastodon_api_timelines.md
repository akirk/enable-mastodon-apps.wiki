
Modify the timelines data returned for `/api/timelines/(home)` requests.


## Example

```php
add_filter( 'mastodon_api_timelines', function( $statuses, $request ) {
    $status = new Entity\Status();
    $status->id = '1';
    $status->content = 'Hello from the timeline!';
    return new WP_REST_Response( array( $status ) );
}, 10, 2 );
```

## Parameters

- *`WP_REST_Response|null`* `$statuses` The statuses data.
- *`WP_REST_Request`* `$request` The request object.

## Returns

`WP_REST_Response` The modified statuses data.

## Files

- [includes/class-mastodon-api.php:2409](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2409)
```php
\apply_filters( 'mastodon_api_timelines', null, $request )
```



[Hooks](Hooks)
