Parts of a snippet can be produced by condition. Condition elements can be used anywhere within a snippet.

There are two kinds of condition statements:

**a) Simple condition**
```HTML
<ps:if test="'{{foo}}' === 'bar'">
  <!-- elements if condition holds true -->
</ps:if>
```

**b) If-then-else condition**
```HTML
<ps:if test="'{{foo}}' === 'bar'">
  <ps:then>
    <!-- elements if condition holds true -->
  </ps:then>
  <ps:else>
    <!-- elements if condition fails -->
  </ps:else>
</ps:if>
```

## `test`-expressions
A `test`-expression will be evaluated as a string. Meaning, you can only access any of variables properties, but not execute methods.

> ### Example:
> ```html
> <!-- this will not work -->
> <ps:if test="typeof {{myObject}} === 'object'">
> ```
> Provide a variable `typeof_myObject = typeof myObject` or test on `{{myObject.constructor.name}}` (which provides an evaluable string) instead.

> ### Example:
> ```html
> <!-- this will work because myArray.lenght is a property -->
> <ps:if test="{{myArray.length}} === 0">
> ```
> You can also use [`<ps:for-empty list="myArray">`](https://github.com/Suppenhuhn79/pagesnippets/wiki/Lists).
