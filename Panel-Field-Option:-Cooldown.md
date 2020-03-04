```yaml
  janitor:
    type: janitor
    label: Clean Cache
    progress: Cleaning Cache...
    job: cleanCache
    cooldown: 2000 # (optional) duration the button keeps colored after response
```

## Settings

| bnomei.janitor.           | Default        | Description               |
|---------------------------|----------------|---------------------------|
| label.cooldown | `2000` | in milliseconds. the field allow you to override this as well. |