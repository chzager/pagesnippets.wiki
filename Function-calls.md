You can call a function anywhere within a snippet.

```html
<ps:call-function name="myFunc" />
```

The function to call is a method of the production [`owner`](https://github.com/Suppenhuhn79/pagesnippets/wiki/3.-Produce)-object.

```javascript
myFunc = function(element, variables)
```
* `element <HTMLElement>` element that is currently produced
* `variables <object>` variables that are used for this element production

No return value expected.

---

## Difference between `ps:call-function` and `ps:postproduction`
* `ps:call-function` is an XML element. The function is executed as soon as this element is processed. The parent element is not finished yet neither following elements are known.
* `ps:postproduction` is an attribute of a non-ps element. The function is exectued after that element and all its children are produced. See [Post production](https://github.com/Suppenhuhn79/pagesnippets/wiki/Post-production).
