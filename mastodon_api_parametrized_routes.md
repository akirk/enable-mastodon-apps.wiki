### Auto-generated Example

```php
add_filter(
    'mastodon_api_parametrized_routes',
    function ( array $array ) {
        // Your code here
        return $array;
    }
);
```

## Parameters

- *`array`* `$array`

## Files

- [includes/class-mastodon-api.php:212](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L212)
```php
apply_filters(
			'mastodon_api_parametrized_routes',
			array(
				'api/v1/accounts/([^/]+)/featured_tags'  => 'api/v1/accounts/$matches[1]/featured_tags',
				'api/v1/accounts/([^/]+)/followers'      => 'api/v1/accounts/$matches[1]/followers',
				'api/v1/accounts/([^/]+)/follow'         => 'api/v1/accounts/$matches[1]/follow',
				'api/v1/accounts/([^/]+)/unfollow'       => 'api/v1/accounts/$matches[1]/unfollow',
				'api/v1/accounts/([^/]+)/statuses'       => 'api/v1/accounts/$matches[1]/statuses',
				'api/v1/statuses/([0-9]+)/context'       => 'api/v1/statuses/$matches[1]/context',
// ...
```



[Hooks](Hooks)
