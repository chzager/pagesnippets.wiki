Snippet-elements that are HTML tags may contain event handler attributes. These are the same as native HTML event attributes, but in the pageSnippets-namespace.

```html
<div ps:onclick="clickHandler">click me!</div>
```

The event handler is a method of the production [`owner`](https://github.com/Suppenhuhn79/pagesnippets/wiki/2.-Produce)-object.

```javascript
clickHandler = function(trigger)
```
* `trigger <Event>` that calls the function

No return value expected.

---

## Difference between `on<event>` and `ps:on<event>`

It is important to know that there is a big difference between the `on<event>`-attribute and the `ps:on<event>`-property.

While `on<event>` will be written to the element as a standard HTML tag attribute, it may contain any JavaScript code (e.g. `onclick="window.alert(event);"`).

With `ps:on<event>` a JavaScript event handler will be attached to the DOM element (e.g. `ps:onclick="clickHandler"`).
