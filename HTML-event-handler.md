```HTML
<div ps:onclick="clickHandler">click me!</div>
```

## Difference between `on<event>` and `ps:on<event>`

It is important to know, that there is a big difference between the `on<event>`attribute and the `ps:on<event>`-property. While `on<event>` will be added to the element as a common HTML element attribute, it may contain any JavaScript code (e.g. `onclick="window.alert(event);"`). With `ps:on<event>` a JavaScript event handler will be attached to the DOM element. This event handler must be a `function` of the [`owner`](https://github.com/Suppenhuhn79/pagesnippets/wiki/produce) object (e.g. `ps:onclick="clickHandler"`).