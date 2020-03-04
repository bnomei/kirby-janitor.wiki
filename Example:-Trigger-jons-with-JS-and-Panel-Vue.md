**Kirby API (post Authentification)**

```js
let janitor = fetch('https://devkit.bnomei.com/api/plugin-janitor/cleancache')
  .then(response => response.json())
  .then(json => {
      console.log(json);
  });
```

**Kirby Panel Vue**

```js
this.$api.get('plugin-janitor/cleancache')
  .then(response => {
    console.log(response)
  })
```