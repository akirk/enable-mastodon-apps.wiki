## Auto-generated Example

```php
add_action(
    'activitypub_send_comment',
    function (
        $comment_ID,
        $type
    ) {
        // Your code here
    },
    10,
    2
);
```

## Parameters

- `$comment_ID`
- `$type`

## Files

- [tests/test-activitypub.php:157](https://github.com/akirk/enable-mastodon-apps/blob/main/tests/test-activitypub.php#L157)
```php
do_action( 'activitypub_send_comment', $comment->comment_ID, $type )
```



[Hooks](Hooks)
