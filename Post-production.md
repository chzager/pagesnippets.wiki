A post-production will be executed after the element and all its children have been produced.

Post-production can be used in any non-ps element within a snippet.

```xml
<div ps:postproduction="postproductionFunc">...</div>
```

The post-production is a method of the production [`owner`](https://github.com/Suppenhuhn79/pagesnippets/wiki/3.-Produce)-object.

```javascript
postproductionFunc = function(element, data)
```

* `element <Element>` the ready produced element that requires post-production
* `data <object>` [placeholders](https://github.com/Suppenhuhn79/pagesnippets/wiki/Placeholders)-data that have been provided to produce the element

No return value expected.
