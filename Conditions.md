Parts of a snippet can be produced by condition. Condition elements can be used anywhere within a snippet.

There are two kinds of condition statements:

**a) Simple condition (if)**
```HTML
<ps:if test="'{{foo}}' === 'bar'">
  <!-- elements -->
</ps:if>
```

**b) If-then-else condition**
```HTML
<ps:if test="'{{foo}}' === 'bar'">
  <ps:then>
    <!-- elements if condition is true -->
  </ps:then>
  <ps:else>
    <!-- elements if condition is false -->
  </ps:else>
</ps:if>
```

## `test`-expressions
A `test`-expression will be evaluated as a string. Meaning, you can only access a variable's value, but not the variable object itself.

> ### Example:
>
> ```html
> <!-- this will not work -->
> <ps:if test="typeof {{myObject}} === 'object'">
> ```
> Provide a variable `"typeof_myObject" = typeof myObject` instead. This represents an evaluable string.
>
> ```html
> <!-- this will not work [I believe it actually does] -->
> <ps:if test="{{myArray.length}} === 0">
> ```
> Use `<ps:for-empty list="myArray">` instead.
