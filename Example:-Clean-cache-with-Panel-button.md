After installing the plugin add this field to any blueprint.

```yaml
  janitor:
    type: janitor
    label: Clean Cache
    progress: Cleaning Cache...
    job: cleanCache
```

This will use the build-in `cleanCache` Job [registered here](https://github.com/bnomei/kirby3-janitor/blob/master/index.php#L16) and [defined here](https://github.com/bnomei/kirby3-janitor/blob/master/classes/CleanCacheFilesJob.php).