
Filters the callable used to schedule thumbnail generation for video uploads.

Return null to use the built-in Videopack integration.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_video_thumbnail_scheduler',
    function (
        Enable_Mastodon_Apps\callable $scheduler = null,
        int $attachment_id
    ) {
        // Your code here
        return $scheduler;
    },
    10,
    2
);
```

## Parameters

- *`Enable_Mastodon_Apps\callable|null`* `$scheduler` Thumbnail scheduler callback.
- *`int`* `$attachment_id` The uploaded attachment ID.

## Files

- [includes/handler/class-media-attachment.php:50](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-media-attachment.php#L50)
```php
\apply_filters( 'mastodon_api_video_thumbnail_scheduler', null, $attachment_id )
```



[Hooks](Hooks)
