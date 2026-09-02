
Filter the WordPress capability required to authorize Mastodon apps.

Defaults to `read` so lower-privileged logged-in users can authorize apps
for read and interaction endpoints. Posting is still guarded separately
by the status creation endpoint.

## Auto-generated Example

```php
add_filter(
    'mastodon_api_authorize_capability',
    function ( string $capability ) {
        // Your code here
        return $capability;
    }
);
```

## Parameters

- *`string`* `$capability` The required WordPress capability.

## Files

- [includes/class-mastodon-oauth.php:235](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-oauth.php#L235)
```php
apply_filters( 'mastodon_api_authorize_capability', 'read' )
```



[Hooks](Hooks)
