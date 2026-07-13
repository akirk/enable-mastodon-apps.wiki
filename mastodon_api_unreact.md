## Auto-generated Example

```php
add_action(
    'mastodon_api_unreact',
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

- [includes/class-mastodon-api.php:2774](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2774)
```php
do_action( 'mastodon_api_unreact', $post_id, $this->get_reaction_for_status_action( 'favourite' ), 'favourite' )
```

- [includes/class-mastodon-api.php:2822](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2822)
```php
do_action( 'mastodon_api_unreact', $post_id, $this->get_reaction_for_status_action( 'bookmark' ), 'bookmark' )
```



[Hooks](Hooks)
