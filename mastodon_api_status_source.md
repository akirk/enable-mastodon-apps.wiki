
Get the status source data.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_status_source',
    function (
        Enable_Mastodon_Apps\Entity\Status_Source $status_source = null,
        int $source_id
    ) {
        // Your code here
        return $status_source;
    },
    10,
    2
);
```

## Parameters

- *`Enable_Mastodon_Apps\Entity\Status_Source|null`* `$status_source` The status source data.
- *`int`* `$source_id` The status ID.

## Returns

`Enable_Mastodon_Apps\Entity\Status_Source|null` The status source data.

## Files

- [includes/class-mastodon-api.php:2899](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2899)
```php
apply_filters( 'mastodon_api_status_source', null, $source_id )
```



[Hooks](Hooks)
