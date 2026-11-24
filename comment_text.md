## Auto-generated Example

```php
add_filter(
    'comment_text',
    function (
        $comment_content,
        $comment,
        array $array
    ) {
        // Your code here
        return $comment_content;
    },
    10,
    3
);
```

## Parameters

- `$comment_content`
- `$comment`
- *`array`* `$array`

## Files

- [includes/class-comment-cpt.php:267](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-comment-cpt.php#L267)
```php
apply_filters( 'comment_text', $comment->comment_content, $comment, array() )
```



[Hooks](Hooks)
