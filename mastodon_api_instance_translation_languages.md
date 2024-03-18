```php
apply_filters( "mastodon_api_instance_translation_languages", array $translation_languages )
```

Modify the translation languages returned for `/api/instance/translation_languages` requests.


Example:
```php
add_filter( 'mastodon_api_instance_translation_languages', function( $translation_languages ) {
    $translation_languages['en'] = array( 'de', 'es', 'fr', 'it', 'ja', 'nl', 'pl', 'pt', 'ru', 'zh' );

    return $translation_languages;
} );
```

## Parameters

- *`array`* `$translation_languages` The instance translation_languages.

## Returns

`array` The modified instance translation_languages.

## Files

- [includes/class-mastodon-api.php:3011](https://github.com/akirk/enable-mastodon-apps/blob/main/includes/class-mastodon-api.php#L3011)


[Hooks](Hooks)
