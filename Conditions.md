Parts of a snippet can be produced by condition. Condition elements can be used anywhere within a snippets.

There are two kinds of condition statements:

**a) Simple condition**
```xml
<ps:if test="'{{foo}}' === 'bar'">
  <!-- elements if condition holds true -->
</ps:if>
```

**b) If-then-else condition**
```xml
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
> Provide a variable `typeof_myObject = typeof myObject` (which provides an evaluable string) instead or test on `'{{myObject.constructor.name}}'`.

Keep in mind to enclose string values in quotes.
