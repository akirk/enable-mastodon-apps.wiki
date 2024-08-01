## Auto-generated Example

```php
add_filter(
    'mastodon_api_edit_status',
    function (
        $ret,
        $post_id,
        $status_text,
        $in_reply_to_id,
        $media_ids,
        $post_format,
        $visibility,
        $scheduled_at,
        $request
    ) {
        // Your code here
        return $ret;
    },
    10,
    9
);
```

## Parameters

- `$ret`
- `$post_id`
- `$status_text`
- `$in_reply_to_id`
- `$media_ids`
- `$post_format`
- `$visibility`
- `$scheduled_at`
- `$request`

## Files

- [includes/class-mastodon-api.php:2340](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2340)
```php
apply_filters( 'mastodon_api_edit_status', null, $post_id, $status_text, $in_reply_to_id, $media_ids, $post_format, $visibility, $scheduled_at, $request )
```



[Hooks](Hooks)
