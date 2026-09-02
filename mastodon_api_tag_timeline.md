
Modify the timelines data returned for `/api/timelines/(tag)/` requests.


## Example

```php
add_filter( 'mastodon_api_tag_timeline', function( $statuses, $request ) {
    $tag = $request->get_param( 'hashtag' );
    $args = array( 'tag' => $tag );
    $posts = get_posts( $args );
    $statuses = array();
    foreach ( $posts as $post ) {
        $statuses[] = apply_filters( 'mastodon_api_status', null, $post->ID, array() );
    }
    return new WP_REST_Response( array_filter( $statuses ) );
}, 10, 2 );
```

## Parameters

- *`WP_REST_Response|null`* `$statuses` The statuses data.
- *`WP_REST_Request`* `$request` The request object.

## Returns

`WP_REST_Response` The modified statuses data.

## Files

- [includes/class-mastodon-api.php:2746](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2746)
```php
\apply_filters( 'mastodon_api_tag_timeline', null, $request )
```



[Hooks](Hooks)
