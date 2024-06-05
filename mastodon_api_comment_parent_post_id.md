
Get the post id that is being responded to.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_comment_parent_post_id',
    function (
        int $in_reply_to_id,
        string $status_text
    ) {
        // Your code here
        return $in_reply_to_id;
    },
    10,
    2
);
```

## Parameters

- *`int`* `$in_reply_to_id` The post ID that is being responded to.
- *`string`* `$status_text` The status text.

## Returns

`int` The post ID that is being responded to.

## Files

- [includes/handler/class-status.php:432](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L432)
```php
apply_filters( 'mastodon_api_comment_parent_post_id', $in_reply_to_id, $status_text )
```

- [includes/handler/class-status.php:506](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L506)
```php
apply_filters( 'mastodon_api_comment_parent_post_id', $in_reply_to_id, $status_text )
```



[Hooks](Hooks)
