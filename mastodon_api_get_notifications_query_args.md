
Get the WP_Query arguments for fetching notifications.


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

- [includes/handler/class-notification.php:142](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-notification.php#L142)
```php
apply_filters(
				'mastodon_api_get_notifications_query_args',
				array(
					'post_type'      => Comment_CPT::CPT,
					'author__not_in' => array( get_current_user_id() ),
				),
				'mention',
				$request
			)
```



[Hooks](Hooks)
