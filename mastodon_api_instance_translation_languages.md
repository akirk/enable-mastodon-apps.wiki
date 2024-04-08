
Modify the translation languages returned for `/api/instance/translation_languages` requests.


### Example

```php
add_filter( 'mastodon_api_instance_translation_languages', function( $translation_languages ) {
    $translation_languages['en'] = array( 'de', 'es', 'fr', 'it', 'ja', 'nl', 'pl', 'pt', 'ru', 'zh' );

    return $translation_languages;
} );
```

### Auto-generated Example

```php
add_filter(
    'mastodon_api_instance_translation_languages',
    function ( array $translation_languages ) {
        // Your code here
        return $translation_languages;
    }
);
```

## Parameters

- *`array`* `$translation_languages` The instance translation_languages.

## Returns

`array` The modified instance translation_languages.

## Files

- [includes/class-mastodon-api.php:2924](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L2924)
```php
apply_filters( 'mastodon_api_instance_translation_languages', array() )
```



[Hooks](Hooks)
