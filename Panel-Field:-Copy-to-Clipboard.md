When you provide a `clipboard` key in your json response Janitor will copy that value to the users clipboard **on next click**. You can provide a new `label` to inform the user about that state change.

```php
return [
    'bnomei.janitor.jobs' => [
        'clipboard' => function (Kirby\Cms\Page $page = null, string $data = null) {
            return [
                'status' => 200,
                'label' => 'Fetched. Click to Copy.',
                'clipboard' => !empty($data) ? $data : 'Janitor',
            ];
        },
    ],
];
```

This plugin using the [Clipboard API](https://developer.mozilla.org/en-US/docs/Web/API/Clipboard_API#interfaces) and that will only work in a secure context - i.e. HTTPS active or localhost (not local domain, actual `localhost`).
