
Filters the media attachment returned by the API.

### Auto-generated Example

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

- [includes/handler/class-status.php:142](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L142)
```php
apply_filters( 'mastodon_api_media_attachment', null, $media_id )
```

- [includes/class-mastodon-api.php:1820](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L1820)
```php
apply_filters( 'mastodon_api_media_attachment', null, $attachment_id )
```



[Hooks](Hooks)
