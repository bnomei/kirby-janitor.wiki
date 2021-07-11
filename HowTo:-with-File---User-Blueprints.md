## File Blueprints

Since v2.5.3 you can also trigger a job if you forward the filename using the data prop. Thanks @S1SYPHOS for suggesting this feature.

**site/blueprints/files/touch.yml**
```yaml
title: Touch File

fields:
  janitor_touchfile:
    type: janitor
    label: Touch Job
    process: Touch Job...
    job: touchfile
    data: '{{ file.filename }}'
```

**config/config.php**
```php
<?php
return [
    // other options...
    'bnomei.janitor.jobs' => [
        'touchfile' => function (Kirby\Cms\Page $page = null, string $data = null) {
            $file = $page->file($data);
            if ($file) {
                touch($file->root());
            }
            return [
                'status' => $file ? 200 : 404,
                'label' => $file ? $file->modified() : $data,
            ];
        },
    ],
];
```

## User Blueprints

Since v2.8. you can also trigger a job if you forward the user using the data prop.

**site/blueprints/users/admin.yml**
```yaml
title: Copy E-Mail

fields:
  janitor_cpemail:
    type: janitor
    label: Copy E-Mail
    job: clipboard
    data: '{{ user.email }}'
```

**config/config.php**
```php
<?php
return [
    // other options...
    'bnomei.janitor.jobs' => [
        'clipboard' => function (Kirby\Cms\Page $page = null, string $data = null) {
             return [
                'status' => 200,
                'label' => 'Fetched. Click to Copy.',
                'clipboard' => $data, // the email address from {{ user.email }}
            ];
        },
    ],
];
```