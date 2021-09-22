You can display a browser confirm dialog that needs to be confirmed before the janitor job is run.

```yml
  janitor:
    type: janitor
    label: Take out the trash
    progress: Taking out the trash...
    job: meAndMyTrash
    confirm: "Do you really want to take out the trash now?"  # <--------
```

> since v2.10.0, thanks to @mrflix (Felix Niklas) for PRing this feature.