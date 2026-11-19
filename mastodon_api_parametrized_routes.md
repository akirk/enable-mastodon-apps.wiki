## Auto-generated Example

```php
add_filter(
    'mastodon_api_parametrized_routes',
    function ( array $string_list ) {
        // Your code here
        return $string_list;
    }
);
```

## Parameters

- *`array`* `$string_list`

## Files

- [includes/class-mastodon-api.php:581](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L581)
```php
apply_filters(
			'mastodon_api_parametrized_routes',
			array(
				'api/v1/statuses/(https?://.+)/context$' => 'api/v1/statuses/$matches[1]/context',
				'api/v1/statuses/(https?://.+)$'         => 'api/v1/statuses/$matches[1]',
				'api/v1/accounts/([^/]+)/endorsements'   => 'api/v1/accounts/$matches[1]/endorsements',
				'api/v1/accounts/([^/]+)/featured_tags'  => 'api/v1/accounts/$matches[1]/featured_tags',
				'api/v1/accounts/([^/]+)/following'      => 'api/v1/accounts/$matches[1]/following',
				'api/v1/accounts/([^/]+)/followers'      => 'api/v1/accounts/$matches[1]/followers',
// ...
```



[Hooks](Hooks)
