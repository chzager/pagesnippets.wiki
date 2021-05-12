Snippets may be grouped.

```xml
<ps:snippet-group name="foo">
  <!-- snippets or snippet-groups -->
</ps:snippet-group>
```

A group may contain multiple snippets and/or multiple snippet-groups. A snippet must not contain groups. But a `<ps:snippet>` and a `<ps:snippet-group>` sibling nodes may have the same name.
