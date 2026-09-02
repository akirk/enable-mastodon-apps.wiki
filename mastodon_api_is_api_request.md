
Filter whether the current request is a Mastodon API request.

Requests that are not are left alone: in particular, their Authorization
header is not validated against the plugin's OAuth tokens.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_is_api_request',
    function ( bool $is_api_request ) {
        // Your code here
        return $is_api_request;
    }
);
```

## Parameters

- *`bool`* `$is_api_request` Whether the request is a Mastodon API request.

## Returns

`bool` Whether the request is a Mastodon API request.

## Files

- [includes/class-mastodon-api.php:126](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L126)
```php
apply_filters( 'mastodon_api_is_api_request', $is_api_request )
```



[Hooks](Hooks)
