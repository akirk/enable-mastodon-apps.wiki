
Filters the media attachment returned by the API.

### Generic Example

```php
add_filter(
    'mastodon_api_media_attachment',
    function ( $media_id ) {
        // Your code here
        return $media_id;
    }
);
```

## Parameters

- `$media_id`

## Returns

`Enable_Mastodon_Apps\Entity\Media_Attachment` The media attachment.

## Files

- [includes/handler/class-status.php:142](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L142)
- [includes/class-mastodon-api.php:1817](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L1817)


[Hooks](Hooks)
