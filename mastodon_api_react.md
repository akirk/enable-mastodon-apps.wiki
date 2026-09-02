## Auto-generated Example

```php
add_action(
    'mastodon_api_react',
    function (
        $post_id,
        $this-_get_reaction_for_status_action,
        string $favourite
    ) {
        // Your code here
    },
    10,
    3
);
```

## Parameters

- `$post_id`
- `$this-_get_reaction_for_status_action`
- *`string`* `$favourite` Other variable names: `$bookmark`

## Files

- [includes/class-mastodon-api.php:2915](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2915)
```php
do_action( 'mastodon_api_react', $post_id, $this->get_reaction_for_status_action( 'favourite' ), 'favourite' )
```

- [includes/class-mastodon-api.php:2963](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2963)
```php
do_action( 'mastodon_api_react', $post_id, $this->get_reaction_for_status_action( 'bookmark' ), 'bookmark' )
```



[Hooks](Hooks)
