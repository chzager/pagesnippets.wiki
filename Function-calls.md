You can call a function anywhere within a snippet.

```html
<ps:call-function name="myFunc"/>
```

The function to call is a method of the production [`owner`](https://github.com/Suppenhuhn79/pagesnippets/wiki/3.-Produce)-object.

```javascript
myFunc = function(element, data)
```
* `element <Element>` element that is currently produced
* `data <object>` [placeholders](https://github.com/Suppenhuhn79/pagesnippets/wiki/Placeholders)-data that have been provided to produce the element

No return value expected.

---

## Difference between Function calls and Post production
* `<ps:call-function>` is an XML element. The function is executed as soon as this element is processed. The parent element is not finished yet neither following elements are known.
* `ps:postproduction="…"` is an attribute of a non-ps element. The function is exectued after that element and all its children are produced. See [Post production](https://github.com/Suppenhuhn79/pagesnippets/wiki/Post-production).
