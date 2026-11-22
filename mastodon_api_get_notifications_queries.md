
Get the queries for fetching notifications.

Every entry is a set of WP_Query arguments that is queried on its own, so that
the post statuses or taxonomy queries a notification source needs don't apply
to the posts of the other sources. The posts the current user authored are
excluded from each of them.


## Example

```php
add_filter( 'mastodon_api_get_notifications_queries', function( $queries, $type ) {
    if ( $type === 'mention' ) {
        $queries[] = array(
            'post_type'   => 'my_message',
            'post_status' => 'my_unread',
        );
    }
    return $queries;
} );
```

## Parameters

- *`array`* `$queries` The queries, each of them WP_Query arguments.
- *`string`* `$type` Type of notifications.
- *`Enable_Mastodon_Apps\object`* `$request` Request object from WP.

## Returns

`array` The modified queries.

## Files

- [includes/handler/class-notification.php:191](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L191)
```php
apply_filters( 'mastodon_api_get_notifications_queries', $queries, 'mention', $request )
```

- [tests/test-notifications-endpoint.php:342](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-notifications-endpoint.php#L342)
```php
apply_filters( 'mastodon_api_get_notifications_queries', array(), 'mention', $this->api_request( 'GET', '/api/v1/notifications' ) )
```



[Hooks](Hooks)
