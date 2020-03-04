## Webhook
Janitor jobs are only available in your frontend code or via the panel. You can not call the unauthentificated. But you can set a `secret` in your config.php file and call the janitor api URL with that secret. This way you do not need the Kirby API to authenticate.

**site/config/config.php**
```
'bnomei.janitor.secret' => 'e9fe51f94eadabf54dbf2fbbd57188b9abee436e',
```

**example URL**
```
https://devkit.bnomei.com/plugin-janitor/cleancache/e9fe51f94eadabf54dbf2fbbd57188b9abee436e
```

## Cronjob with URL Secret

You can also use the secret to trigger a job using wget or curl.

```php
wget https://devkit.bnomei.com/plugin-janitor/cleancache/e9fe51f94eadabf54dbf2fbbd57188b9abee436e --delete-after
// or
curl -s https://devkit.bnomei.com/plugin-janitor/cleancache/e9fe51f94eadabf54dbf2fbbd57188b9abee436e > /dev/null
```

## Cronjob with composer

add a new composer script
```json
{
  "scripts": {
    "backupzip": [
      "php site/plugins/kirby3-janitor/janitor backupzip"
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