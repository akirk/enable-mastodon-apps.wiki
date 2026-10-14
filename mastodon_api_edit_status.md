
Filter the edited status.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_edit_status',
    function (
        Enable_Mastodon_Apps\Entity\Status $status = null,
        int $post_id,
        string $status_text,
        string $in_reply_to_id = null,
        array $media_ids = null,
        string $post_format,
        string $visibility,
        string $scheduled_at = null,
        WP_REST_Request $request,
        string $language = null
    ) {
        // Your code here
        return $status;
    },
    10,
    10
);
```

## Parameters

- *`Enable_Mastodon_Apps\Entity\Status|null`* `$status` The status data.
- *`int`* `$post_id` The post ID to edit.
- *`string`* `$status_text` The status text.
- *`string|null`* `$in_reply_to_id` The ID of the post to reply to.
- *`array|null`* `$media_ids` The media IDs.
- *`string`* `$post_format` The post format.
- *`string`* `$visibility` The visibility.
- *`string|null`* `$scheduled_at` The scheduled date.
- *`WP_REST_Request`* `$request` The request object.
- *`string|null`* `$language` The ISO 639 language code of the status.

## Returns

`Enable_Mastodon_Apps\Entity\Status|null` The status data.

## Files

- [includes/class-mastodon-api.php:3145](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3145)
```php
apply_filters( 'mastodon_api_edit_status', null, $post_id, $status_text, $in_reply_to_id, $media_ids, $post_format, $visibility, $scheduled_at, $request, $language )
```



[Hooks](Hooks)
