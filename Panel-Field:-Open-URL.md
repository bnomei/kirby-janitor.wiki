When you provide a `href` key in your json response it Janitor will open that URL in same window.

```php
return [
    'bnomei.janitor.jobs' => [
        'openurl' => function (Kirby\Cms\Page $page = null, string $data = null) {
            return [
                'status' => 200,
                'href' => 'https://github.com/bnomei/kirby3-janitor',
            ];
        },
    ],
];
```