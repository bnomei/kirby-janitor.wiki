## Built-in Jobs

### flushPages 
calls `flush()` on kirbys core pages cache.

### cleanCache
removes all cache-files from custom caches or plugins.

### cleanContent
cleans content files in removing all data that does not have a field setup in blueprint. based on @texnixe [cookbook](https://getkirby.com/docs/cookbook/extensions/content-file-cleanup)

### cleanSessions
triggers garbage collection for Sessions.

### flushSessions
removes all session-files.

### backupZip 
saves `content` and `site/accounts` to a zip at `site/backups/{TIMESTAMP}.zip` [options](https://github.com/bnomei/kirby3-janitor/blob/master/classes/BackupZipJob.php#L23)

### render 
renders all pages (with multi-language support) and generates all thumbs from their *.job files by default.
Render all pages `janitor('render')` or just a single page `janitor('render', $page, 'page')`.

### thumbs 
process all existing *.job files to create thumbs. Use this for [generating thumbs on file upload](https://github.com/bnomei/kirby3-janitor/wiki/Setup:-Thumbs-on-Upload) as well.
Thumbs for all pages `janitor('thumbs')` or just those of a single page `janitor('thumbs', $page, 'page')`.


## Related to other Plugins


### flushLapse
flushes cache used by [lapse plugin](https://github.com/bnomei/kirby3-lapse).

### flushRedisDB
flushes DB used by [redis cache driver plugin](https://github.com/bnomei/kirby3-redis-cachedriver).

### reindexAutoID 
forces a re-index of the [autoid plugin](https://github.com/bnomei/kirby3-autoid).

