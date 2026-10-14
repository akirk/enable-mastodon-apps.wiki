
Filters the media attachment returned by the API.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_media_attachment',
    function (
        array $media_attachment,
        int $attachment_id
    ) {
        // Your code here
        return $media_attachment;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$media_attachment` The media attachment.
- *`int`* `$attachment_id` The attachment ID.

## Returns

`Enable_Mastodon_Apps\Entity\Media_Attachment` The media attachment.

## Files

- [includes/class-mastodon-api.php:2614](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2614)
```php
apply_filters( 'mastodon_api_media_attachment', null, $attachment_id )
```

- [includes/handler/class-status.php:303](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L303)
```php
apply_filters( 'mastodon_api_media_attachment', null, $media_id )
```

- [includes/handler/class-status.php:937](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L937)
```php
apply_filters( 'mastodon_api_media_attachment', null, $media_id )
```



[Hooks](Hooks)
