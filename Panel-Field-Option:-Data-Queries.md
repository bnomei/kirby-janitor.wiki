The `data` properties will be parsed for queries. You can use that to for example forward the current panel users email to your custom job.

```yaml
janitor_query:
  type: janitor
  label: Query '{{ user.email }}'
  job: query
  data: '{{ user.email }}'
```

```php
'query' => function (Kirby\Cms\Page $page = null, string $data = null) {
    return [
        'status' => 200,
        'label' => $data, // this is the current panel users email
    ];
},
```

> TIP: this can used to create [buttons on pages in draft mode](https://github.com/bnomei/kirby3-janitor/wiki/HowTo:-Custom-Jobs#working-with-page-objects-in-draft-mode).