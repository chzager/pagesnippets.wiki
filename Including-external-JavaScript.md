A [pageSnippet file](https://github.com/Suppenhuhn79/pagesnippets/wiki/1.-Define) may include references to JavaScript files.

```xml
<ps:script src="url"/>
```

On [import](https://github.com/Suppenhuhn79/pagesnippets/wiki/2.-Import) this JavaScript references will be added as `<script src="url"></script>`-elements to the document `<head>`.

Already existing scripts are recognised and not added again.

`pageSnippet.import()` will not resolve untill all script files have been loaded (or loading failed). That means, in `pageSnippets.<snippet>.produce()` you can securly refer to functions and objects availible only after that script files are loaded.

`<ps:script>` is allowed in the root element only.
