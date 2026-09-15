
Filter the language of a status.

Allows replacing where the language of a post is read from, e.g. a multilingual
plugin that keeps its own record of a post's language.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_status_language',
    function (
        string $language = null,
        WP_Post $post
    ) {
        // Your code here
        return $language;
    },
    10,
    2
);
```

## Parameters

- *`string|null`* `$language` The stored ISO 639 language code, null when the post has none.
- *`WP_Post`* `$post` The post the status is created from.

## Returns

`string|null` The language code, null to fall back to the site language.

## Files

- [includes/handler/class-status.php:342](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-status.php#L342)
```php
apply_filters( 'mastodon_api_status_language', $language ? $language : null, $post )
```



[Hooks](Hooks)
