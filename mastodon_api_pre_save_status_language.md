
Short-circuit storing the language of a status.

Allows replacing where the language of a post is stored, e.g. a multilingual
plugin that keeps its own record of a post's language. Return true when the
language has been stored elsewhere, so it is not stored as post meta.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_pre_save_status_language',
    function (
        bool $stored,
        int $post_id,
        string $language
    ) {
        // Your code here
        return $stored;
    },
    10,
    3
);
```

## Parameters

- *`bool`* `$stored` Whether the language has been stored. Default false.
- *`int`* `$post_id` The post ID.
- *`string`* `$language` The ISO 639 language code the app submitted.

## Returns

`bool` Whether the language has been stored elsewhere.

## Files

- [includes/handler/class-status.php:390](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L390)
```php
apply_filters( 'mastodon_api_pre_save_status_language', false, $post_id, $language )
```



[Hooks](Hooks)
