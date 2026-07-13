
Fetch a status by its remote URL.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_status_by_url',
    function (
        Enable_Mastodon_Apps\Entity\Status $status = null,
        string $url
    ) {
        // Your code here
        return $status;
    },
    10,
    2
);
```

## Parameters

- *`Enable_Mastodon_Apps\Entity\Status|null`* `$status` The status data.
- *`string`* `$url` The remote URL of the status.

## Returns

`Enable_Mastodon_Apps\Entity\Status|null` The status data.

## Files

- [includes/class-mastodon-api.php:3002](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3002)
```php
apply_filters( 'mastodon_api_status_by_url', null, $remapped_url )
```



[Hooks](Hooks)
