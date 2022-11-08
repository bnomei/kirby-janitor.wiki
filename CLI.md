This plugin comes with an executable php script called `janitor` to use in the terminal/console. 

### Alias
You can use it with an *alias* like this:

```
cd your/project/folder/root
alias janitor='php site/plugins/kirby3-janitor/janitor'
alias janitor2g='php -d memory_limit=2G site/plugins/kirby3-janitor/janitor'
janitor --help
```

> TIP: Depending on your OS you might need to make the script executable with `chmod 0755 site/plugins/kirby3-janitor/janitor` first.

> TIP: Janitor tries to figure this our itself but if it does not work and you are using a custom folder setup you might need to tell the janitor where to get the kirby instance from like this `janitor --kirby /public myJob`. See **Arguments** below.

### CLI Arguments
 ```
janitor --help

Usage: janitor 
[-f format, --format format (default: label)] 
[-h, --help] 
[-k kirby, --kirby kirby (default: /)] 
[-l, --list] 
[-v, --verbose]
[-t, --tinker] 
[-d, --down]
[-u, --up]
[-q, --quiet]
[job]
...
```

### Tinker, Maintenance up and down

- `janitor --tinker` will start a very simple REPL session.
- `janitor --down` will put your frontend in maintenance mode. Panel will still be usable.
- `janitor --up` will stop the maintenance mode.

### Example: Built-in Jobs

**create zip with backup of accounts and content**
```
janitor backupzip

Files: 1234
======================================================================> 100%
Closing zip...
{YOURDIR}/site/backups/{TIMESTAMP}.zip
200
```

> folder might be `site/backups` but actually depends on where your account folder is for technical reasons.

**pre-generate all thumbs**
```
janitor render

Pages: 57
Languages: 2
Rendering...
======================================================================> 100%
Duration in seconds: 54
200
```

```
janitor thumbs

Jobs found: 560
======================================================================> 100%
Thumbs created: 560
Duration in seconds: 100
200
```

### Examples

Examples based on the [jobs defined for unittests](https://github.com/bnomei/kirby3-janitor/blob/master/tests/site/config/config.php) from this plugin:

**clean with dynamic progressbar**
```
janitor --verbose cleanCache

Using Kirby instance from: {PROJECT}/janitor-7848cb3c7677f4ff109682b2d9cd9978d46f7de8.php
======================================================================> 100%
200
```

**print as table**
```
janitor --format table whistle

----------------
| status | 200 |
----------------
| label  | ♫   |
----------------
```

**print as json and store as file**
```
janitor --format json heist | cat > heist-$(date +%s).json
cat heist-1573147345.json

{
    "status": 200,
    "label": "7 Coins looted at Bank!"
}

```

### Kirby Instance Loader

The CLI needs to load the same Kirby Instance your website does. To achieve this the CLI attempts to create a special file named `janitor-{HASH}.php` based on your public `index.php`. It only comments out the `echo` statement.