A post-production will be executed after the element and all its children have been produced.

Post-production can be used in any non-ps element within a ps:snippet.

```HTML
<div ps:postproduction="postproductionFunc">...</div>
```

```Javascript
function postproductionFunc (element, variables)
{
  // do something
};
```

* `element <HTMLElement>` is the ready produced element that requires post-production.
* `variables <object>` that have been provided to produce the element.
