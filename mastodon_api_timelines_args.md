
Filter the query arguments for the timeline.

### Auto-generated Example

```php
add_filter(
    'mastodon_api_timelines_args',
    function (
        array $args,
        WP_REST_Request $request
    ) {
        // Your code here
        return $args;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$args` The query arguments.
- *`WP_REST_Request`* `$request` The request object.

## Returns

`array` The modified query arguments.

## Files

- [includes/handler/class-timeline.php:56](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-timeline.php#L56)
```php
apply_filters( 'mastodon_api_timelines_args', $args, $request )
```

- [includes/handler/class-timeline.php:86](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-timeline.php#L86)
```php
apply_filters( 'mastodon_api_timelines_args', $args, $request )
```

- [includes/handler/class-timeline.php:116](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-timeline.php#L116)
```php
apply_filters( 'mastodon_api_timelines_args', $args, $request )
```

- [includes/handler/class-search.php:83](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/handler/class-search.php#L83)
```php
apply_filters( 'mastodon_api_timelines_args', $args, $request )
```



[Hooks](Hooks)
