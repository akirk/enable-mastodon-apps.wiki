## Auto-generated Example

```php
add_action(
    'mastodon_api_react',
    function (
        $post_id,
        $this-_get_reaction_for_status_action
    ) {
        // Your code here
    },
    10,
    2
);
```

## Parameters

- `$post_id`
- `$this-_get_reaction_for_status_action`

## Files

- [includes/class-mastodon-api.php:2712](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2712)
```php
do_action( 'mastodon_api_react', $post_id, $this->get_reaction_for_status_action( 'favourite' ) )
```

- [includes/class-mastodon-api.php:2760](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2760)
```php
do_action( 'mastodon_api_react', $post_id, $this->get_reaction_for_status_action( 'bookmark' ) )
```



[Hooks](Hooks)
