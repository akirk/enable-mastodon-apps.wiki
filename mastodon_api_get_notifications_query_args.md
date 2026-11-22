
Get the WP_Query arguments for fetching notifications.

This filter provides a single query that all its callers need to share. Since
WP_Query applies post statuses and taxonomy queries to every post type in it,
one caller can filter out another caller's posts. Prefer the
mastodon_api_get_notifications_queries filter, which queries each source
separately.


## Example

```php
add_filter( 'mastodon_api_get_notifications_query_args', function( $args, $type ) {
    if ( $type === 'notification' ) {
        $args['post_type'] = 'notification';
    }
    return $args;
} );
```

## Parameters

- *`array`* `$args` WP_Query arguments.
- *`string`* `$type` Type of notifications.
- *`Enable_Mastodon_Apps\object`* `$request` Request object from WP.

## Returns

`array` The modified WP_Query arguments.

## Files

- [includes/handler/class-notification.php:155](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L155)
```php
apply_filters(
				'mastodon_api_get_notifications_query_args',
				$base_args,
				'mention',
				$request
			)
```



[Hooks](Hooks)
