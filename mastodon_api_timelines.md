
Modify the timelines data returned for `/api/timelines/(home)` requests.


## Example

```php
```

## Parameters

- *`Enable_Mastodon_Apps\Entity\Status[]`* `$statuses` The statuses data.
- *`WP_REST_Request`* `$request` The request object.

## Returns

`Enable_Mastodon_Apps\Entity\Status[]` The modified statuses data.

## Files

- [includes/class-mastodon-api.php:2125](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2125)
```php
\apply_filters( 'mastodon_api_timelines', null, $request )
```



[Hooks](Hooks)
