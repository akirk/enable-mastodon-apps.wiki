`apply_filters( "mastodon_api_public_timeline", Enable_Mastodon_Apps\Entity\Status[] $statuses, Enable_Mastodon_Apps\WP_REST_Request $request )`

Modify the public timelines data returned for `/api/timelines/(public)` requests.


Example:
```php
```

## Parameters

- *`Enable_Mastodon_Apps\Entity\Status[]`* `$statuses` The statuses data.
- *`Enable_Mastodon_Apps\WP_REST_Request`* `$request` The request object.

## Returns

`Enable_Mastodon_Apps\Entity\Status[]` The modified statuses data.

## Files

- [includes/class-mastodon-api.php:1495](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L1495)


[Hooks](Hooks)
