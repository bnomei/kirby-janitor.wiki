When you provide a `download` key in your json response it Janitor will try to trigger a download. This only works on files from the same domain as you current kirby installation.

```php
return [
    'bnomei.janitor.jobs' => [
        'download' => function (Kirby\Cms\Page $page = null, string $data = null) {
            return [
                'status' => 200,
                'download' => 'https://raw.githubusercontent.com/bnomei/kirby3-janitor/master/kirby3-janitor-screenshot-1.gif',
            ];
        },
    ],
];
```