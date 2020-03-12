You have multiple choices how to per-generate thumbs with Janitor. Keep in mind that generating thumbs may take a long time and most webservers have a 30sec timeout for PHP. So using a Janitor button to trigger gernation of ALL thumbs is not a good idea. But this limit does not apply if you use the Janitor via the [CLI](https://github.com/bnomei/kirby3-janitor/wiki/CLI#example-built-in-jobs), [CLI+CRON](https://github.com/bnomei/kirby3-janitor/wiki/Setup:-Secret-and-CRON#cronjob-with-composer) or if you can limit the scope for what it should generate thumbs like when only generating very few thumbs (like on file upload).

## File upload hook

You just need to set the config `thumbsOnUpload` to `true` like this and Janitor will take care of the rest.

**/site/config/config.php**
```php
return [
    // other options
    'bnomei.janitor.thumbsOnUpload' => true,
];
```

## Headless

> ⚠️ Janitor will create thumbs based on the **html render output** of the files parent page. If you want to pre-render just a few specific sizes or when using Kirby as a headless CMS and you do _not_ have html render output consider [reading this forum post](https://forum.getkirby.com/t/generating-thumbs-on-upload/12514/2?u=bnomei).

**/site/config/hooks-file.php**
```php
<?php
return function($file) {
    if($file->isResizable()) {
        $widths = option('thumbs.srcset.default', [320, 1200]);
        foreach($widths as $width) {
            try {
                $resizedImage = $file->resize($width)->save();
            }
            catch (Exception $e) {
                throw new Exception($e->getMessage());
            }
        }
    }
}
```

**/site/config/config.php**
```php
<?php
return [
    // other options
    'file.create:after' => require 'hooks-file.php',
    'file.replace:after' => require 'hooks-file.php',
    'file.update:after' => require 'hooks-file.php',
];
```

## Settings

| bnomei.janitor.           | Default        | Description               |
|---------------------------|----------------|---------------------------|
| thumbsOnUpload | `false` | turn on/off thumb generation on upload |