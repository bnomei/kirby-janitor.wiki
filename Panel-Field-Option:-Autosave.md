> Since v2.9.0

If you set the `autosave: true` option at the field the button will save the current Page if necessary, trigger a page refresh to get the updated data and the trigger the janitor job again.

```yaml
  janitor:
    type: janitor
    label: Generate PDF
    progress: Generating PDF...
    job: myPdfGenerator
    autosave: true            # <--------
```

