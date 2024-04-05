```php
add_filter(
    'mastodon_api_timelines_args',
    function (
        array ,
        Enable_Mastodon_Apps\WP_REST_Request $request
    ) {
        // Your code here
        return $request;
    },
    10,
    2
);
```

Filter the query arguments for the timeline.

## Parameters

- *`array`* ``          $args    The query arguments.
- *`Enable_Mastodon_Apps\WP_REST_Request`* `$request` The request object.

## Returns

`array` The modified query arguments.

## Files

- [includes/handler/class-timeline.php:56](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-timeline.php#L56)
- [includes/handler/class-timeline.php:86](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-timeline.php#L86)
- [includes/handler/class-timeline.php:116](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-timeline.php#L116)
- [includes/handler/class-search.php:83](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-search.php#L83)


[Hooks](Hooks)
