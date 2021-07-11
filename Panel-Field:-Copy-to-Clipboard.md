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