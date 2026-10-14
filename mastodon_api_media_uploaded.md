
Fires after a media attachment was uploaded through the Mastodon API.

## Auto-generated Example

```php
add_action(
    'mastodon_api_media_uploaded',
    function (
        int $attachment_id,
        WP_REST_Request $request
    ) {
        // Your code here
    },
    10,
    2
);
```

## Parameters

- *`int`* `$attachment_id` The uploaded attachment ID.
- *`WP_REST_Request`* `$request` The REST request.

## Files

- [includes/class-mastodon-api.php:2652](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2652)
```php
do_action( 'mastodon_api_media_uploaded', $attachment_id, $request )
```



[Hooks](Hooks)
