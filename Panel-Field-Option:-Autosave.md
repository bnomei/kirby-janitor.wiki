> Since v2.9.0

If you set the `autosave: true` option at the field the button will save the current Page if necessary, wait for the updated data to be written and the trigger the janitor job.

```yaml
  janitor:
    type: janitor
    label: Generate PDF
    progress: Generating PDF...
    job: myPdfGenerator
    autosave: true            # <--------
```

