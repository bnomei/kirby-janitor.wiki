When you provide a `reload` key in your json response with a value of `true`  Janitor will reload the current panel view after getting that response.

```php
return [
    'bnomei.janitor.jobs' => [
        'reload' => function (Kirby\Cms\Page $page = null, string $data = null) {
            return [
                'status' => 200,
                'reload' => true, // will trigger JS location.reload in panel
            ];
        },
    ],
];
```