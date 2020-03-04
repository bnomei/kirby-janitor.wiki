## New Custom jobs from Closures

### register and define a job as callback aka closure
**site/config/config.php**
```php
'bnomei.janitor.jobs' => [
    'aweSomeItCouldBe' => function (Kirby\Cms\Page $page = null, string $data = null) {
        // $page => page object where the button as pressed
        // $data => 'my custom data'
        return [
            'status' => 200,
            'label' => $page->title() . ' ' . $data,
        ];
    },
]
```

### add a panel button
```yaml
  janitor:
    type: janitor
    label: Awesome
    progress: Awesome...
    job: aweSomeItCouldBe
```

### call it in php
```php
$success = janitor('aweSomeItCouldBe'); // boolean

// or with context page and data
$json = janitor('aweSomeItCouldBe', $page, 'ルパン三世', true);
// array [status=>200, label=>title and data]
```

## New Custom Jobs from Classes

Since this is a bit more advanced it got its own wiki page. [Check it out](https://github.com/bnomei/kirby3-janitor/wiki/HowTo:-Jobs-from-Classes) if know your way around Janitor and PHP Classes.

## Existing Jobs
If you allready have a list of callbacks you want to register you can use the `extends` option like this. Example: `'bnomei.janitor.jobs.extends' => ['bvdputte.kirbyqueue.queues']` will load all classnames or callbacks defined in `option('bvdputte.kirbyqueue.queues')` as well.

## Settings

| bnomei.janitor.           | Default        | Description               |
|---------------------------|----------------|---------------------------|
| jobs | `array of classnames or callbacks` | array of `['key' => function() { return []; } ]` |
| jobs.extends | `[]` | array of names to other job definitions. example: `['bvdputte.kirbyqueue.queues']` |