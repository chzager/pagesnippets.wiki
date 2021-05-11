A post-production will be executed after the element and all its children have been produced.

Post-production can be used in any non-ps element within a snippet.

```xml
<div ps:postproduction="postproductionFunc">...</div>
```

The post-production is a method of the production [`owner`](https://github.com/Suppenhuhn79/pagesnippets/wiki/2.-Produce)-object. No return value expected.

```javascript
function postproductionFunc(element, variables)
```

* `element <HTMLElement>` the ready produced element that requires post-production
* `variables <object>` variables that have been provided to produce the element

No return value expected.
