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

### Working with Page-Objects in 'draft'-mode

If you need a Janitor button on a page draft you need a little trick since a draft can not be found using the `page()`-helper and thus hidden. This one is for you [@vauvarin](https://github.com/vauvarin).

```yaml
  janitor:
    type: janitor
    label: Awesome
    progress: Awesome...
    job: buttonOnADraftOrPage
    data : '{{ page.id }}'
```

```php
'bnomei.janitor.jobs' => [
    'buttonOnADraftOrPage' => function (Kirby\Cms\Page $page = null, string $data = null) {
        // $page => might be null, if it is a draft
        // $data => this is the page.id from the data query
        if ($page === null) {
            $page = site()->index(true)->findByID($data); 
        }
        return [
            'status' => 200,
            'label' => $page->title()->value(), // or $page->title().''
        ];
    },
]
```

> TIP: since `site()->index(true)` might not be very performant consider using `data : '{{ page.parent.id }}#{{ page.id }}'` and `page(explode('#', $data)[0])->findPageOrDraft(explode('#', $data)[1])`. Alternatively use...

A) the [Bolt plugin](https://github.com/bnomei/kirby3-bolt) to skip using `site->index`
- forward `data: '{{ page.diruri }}'`
- retrieve with `$page = bolt($data);` 

B) use [Autoid Plugin](https://github.com/bnomei/kirby3-autoid) (can use Bolt plugin automatically) if you can make use of the autoid for references etc.
- forward `data: '{{ page.autoid }}'`
- retrieve with `$page = autoid($data);` 


## New Custom Jobs from Classes

Since this is a bit more advanced it got its own wiki page. [Check it out](https://github.com/bnomei/kirby3-janitor/wiki/HowTo:-Jobs-from-Classes) if know your way around Janitor and PHP Classes.

## Existing Jobs
If you allready have a list of callbacks you want to register you can use the `jobs-extends` option like this. Example: `'bnomei.janitor.jobs-extends' => ['bvdputte.kirbyqueue.queues']` will load all classnames or callbacks defined in `option('bvdputte.kirbyqueue.queues')` as well.

## Settings

| bnomei.janitor.           | Default        | Description               |
|---------------------------|----------------|---------------------------|
| jobs | `array of classnames or callbacks` | array of `['key' => function() { return []; } ]` |
| jobs-extends | `[]` | array of names to other job definitions. example: `['bvdputte.kirbyqueue.queues']` |