A [pageSnippet file](https://github.com/Suppenhuhn79/pagesnippets/wiki/1.-Define) may include references to CSS stylesheet files.

```xml
<ps:stylesheet src="url"/>
```

On [import](https://github.com/Suppenhuhn79/pagesnippets/wiki/2.-Import) this stylesheets will be added as `<link rel="stylesheet" href="url"/>` to the document `<head>`.

Already existing stylesheets are recognised and not added again.

`<ps:stylesheet>` is allowed in the root element only.
