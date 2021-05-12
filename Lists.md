[Variables](https://github.com/Suppenhuhn79/pagesnippets/wiki/Variables) that are arrays can be iterated. For each item in the array the child elements will be produced.

```html
<ps:for-each list="myArray">
  <!-- elements-->
</ps:for-each>
```

Each array item will get additional properties:
* `_position <number>` the items position within the array, starting at 1
* `_length <number>` the total count of the arrays items

If the array items are simple types (string, number or boolean), the array items will be transformed to objects having the `_position` and `_length`-properties. The original value will become the `_value`-property.

> ### Example:
> #### Snippet:
> ```xml
> <?xml version="1.0" encoding="utf-8" standalone="yes"?>
> <ps:pagesnippets xmlns:ps="https://github.com/Suppenhuhn79/pagesnippets">
>   <ps:snippet name="nameslist">
>     <div>
>       <ps:for-each list="names">
>         <div>{{_position}}. {{_value}}</div>
>       </ps:for-each>
>     </div>
>   </ps:snippet>
> </ps:pagesnippets>
> ```
> #### Script:
> ```javascript
> var variables = {
>   "names": ["Alice", "Bob", "Charly"]
> };
> document.body.appendChild(pageSnippets.nameslist.produce(this, variables));
> ```
> #### Results in:
> ```html
> <div>
>   <div>1. Alice</div>
>   <div>2. Bob</div>
>   <div>3. Charly</div>
> </div>
> ```


## Function calls / postproduction

If there is a [`<ps:call-function>`](https://github.com/Suppenhuhn79/pagesnippets/wiki/Function-calls)-element among the child elements or any of them contains a [`ps:postproduction="func"`](https://github.com/Suppenhuhn79/pagesnippets/wiki/Post-production)-attribute, the *variables* provided to the function is the current array item.

## Empty arrays

You can produce extra output for empty arrays.

```html
<ps:for-empty list="myArray">
  <!-- elements in case the list does not have any items -->
</ps:for-empty>
```

That is equivalent to `<ps:if test="{{myArray.lenght}} === 0">`.
