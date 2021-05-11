## Simple if
```HTML
<ps:if test="'{{foo}}' === 'bar'">
  <!-- your HTML -->
</ps:if>
```

## If-then-else
```HTML
<ps:if test="'{{foo}}' === 'bar'">
  <ps:then>
    <!-- your HTML if condition is true -->
  </ps:then>
  <ps:else>
    <!-- your HTML if condition is false -->
  </ps:else>
</ps:if>
```