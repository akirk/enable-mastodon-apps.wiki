## Auto-generated Example

```php
add_filter(
    'mastodon_api_submit_status',
    function (
        $ret,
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
    8
);
```

## Parameters

- `$ret`
- `$status_text`
- `$in_reply_to_id`
- `$media_ids`
- `$post_format`
- `$visibility`
- `$scheduled_at`
- `$request`

## Files

- [includes/class-mastodon-api.php:1709](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L1709)
```php
apply_filters( 'mastodon_api_submit_status', null, $status_text, $in_reply_to_id, $media_ids, $post_format, $visibility, $scheduled_at, $request )
```



[Hooks](Hooks)
