After installing the plugin add this field to any blueprint.

```yaml
  janitor:
    type: janitor
    label: Clean Cache
    progress: Cleaning Cache...
    job: cleanCache
    cooldown: 2000 # (optional) duration in ms the button keeps its color after response
```

This will use the build-in `cleanCache` Job [registered here](https://github.com/bnomei/kirby3-janitor/blob/master/index.php#L16) and [defined here](https://github.com/bnomei/kirby3-janitor/blob/master/classes/CleanCacheFilesJob.php).

## Settings

| bnomei.janitor.           | Default        | Description               |
|---------------------------|----------------|---------------------------|
| label.cooldown | `2000` | in millisecondss. the field allow you to override this as well. |