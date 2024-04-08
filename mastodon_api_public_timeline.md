
Modify the public timelines data returned for `/api/timelines/(public)` requests.


### Example

```php
```

### Auto-generated Example

```php
add_filter(
    'mastodon_api_public_timeline',
    function (
        Enable_Mastodon_Apps\Entity\Status[] $statuses,
        WP_REST_Request $request
    ) {
        // Your code here
        return $statuses;
    },
    10,
    2
);
```

## Parameters

- *`Enable_Mastodon_Apps\Entity\Status[]`* `$statuses` The statuses data.
- *`WP_REST_Request`* `$request` The request object.

## Returns

`Enable_Mastodon_Apps\Entity\Status[]` The modified statuses data.

## Files

- [includes/class-mastodon-api.php:1940](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L1940)
```php
apply_filters( 'mastodon_api_public_timeline', null, $request )
```



[Hooks](Hooks)
