
Filters the media attachment returned by the API.

### Generic Example

```php
add_filter(
    'mastodon_api_media_attachment',
    function (
        array $media_attachment,
        int 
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
- *`int`* ``  $attachment_id    The attachment ID.

## Returns

`Enable_Mastodon_Apps\Entity\Media_Attachment` The media attachment.

## Files

- [includes/handler/class-status.php:142](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L142)
- [includes/class-mastodon-api.php:1817](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L1817)


[Hooks](Hooks)
