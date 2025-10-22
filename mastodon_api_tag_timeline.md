
Modify the timelines data returned for `/api/timelines/(tag)/` requests.


## Example

```php
```

## Parameters

- *`Enable_Mastodon_Apps\Entity\Status[]`* `$statuses` The statuses data.
- *`WP_REST_Request`* `$request` The request object.

## Returns

`Enable_Mastodon_Apps\Entity\Status[]` The modified statuses data.

## Files

- [includes/class-mastodon-api.php:2331](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2331)
```php
\apply_filters( 'mastodon_api_tag_timeline', null, $request )
```



[Hooks](Hooks)
