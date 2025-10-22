## Auto-generated Example

```php
add_filter(
    'mastodon_api_account_id',
    function (
        $ret,
        $in_reply_to_id
    ) {
        // Your code here
        return $ret;
    },
    10,
    2
);
```

## Parameters

- `$ret`
- `$in_reply_to_id`

## Files

- [includes/class-comment-cpt.php:274](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-comment-cpt.php#L274)
```php
apply_filters( 'mastodon_api_account_id', null, $status->in_reply_to_id )
```



[Hooks](Hooks)
