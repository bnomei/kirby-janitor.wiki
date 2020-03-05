## Webhook
Janitor jobs are only available in your frontend code or via the panel. You can not call the api unauthenticated. But you can set a `secret` in your config.php file and call the janitor api URL with that secret. This way you do not need the Kirby API to authenticate.

**site/config/config.php**
```
'bnomei.janitor.secret' => 'e9fe51f94eadabf54',
```

**example URL**
```
https://devkit.bnomei.com/plugin-janitor/backupzip/e9fe51f94eadabf54
```

## Cronjob with URL Secret

You can also use the secret to trigger a job using wget or curl.

```php
wget https://devkit.bnomei.com/plugin-janitor/backupzip/e9fe51f94eadabf54 --delete-after
// or
curl -s https://devkit.bnomei.com/plugin-janitor/backupzip/e9fe51f94eadabf54 > /dev/null
```

## Cronjob with composer

add a new composer script

**composer.json**
```json
{
  "scripts": {
    "backupzip": [
      "php site/plugins/kirby3-janitor/janitor backupzip"
    ],
    "thumbs": [
      "php site/plugins/kirby3-janitor/janitor thumbs"
    ]
  }
}
```

in your cron schelduler add the following command

```
cd /path/to/my/kirby/project/root && composer backupzip
```

## Settings

| bnomei.janitor.           | Default        | Description               |
|---------------------------|----------------|---------------------------|
| secret | `null` | any string or callback |