
Modify the tag data returned for `/api/v1/tags/:name` requests.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_tag',
    function (
        Enable_Mastodon_Apps\Entity\Tag $tag = null,
        WP_REST_Request $request
    ) {
        // Your code here
        return $tag;
    },
    10,
    2
);
```

## Parameters

- *`Enable_Mastodon_Apps\Entity\Tag|null`* `$tag` The tag data.
- *`WP_REST_Request`* `$request` The request object.

## Returns

`Enable_Mastodon_Apps\Entity\Tag` The tag data.

## Files

- [includes/class-mastodon-api.php:2785](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2785)
```php
\apply_filters( 'mastodon_api_tag', null, $request )
```



[Hooks](Hooks)
