If you set the `unsaved: false` option at the field the button will be disabled if current page has unsaved changes. It will instantly unlock if the current page is saved.

```yaml
  janitor:
    type: janitor
    label: Clean Cache
    progress: Cleaning Cache...
    job: cleanCache
    unsaved: false            # <--------
```