Welcome to the **Prefab Paragraphs** wiki!

## Important note

The width style field does not work well if the Paragraphs field is placed in a layout region that has sidebars or other elements on the left or right. The CSS makes some assumptions here and the results can be off-centered if used in a sidebar context, for example.

```
.paragraphs-item.fullwidth, .paragraphs-item.contained {
  width: 100vw;
  margin-left: calc(50% - 50vw);
  margin-right: calc(50% - 50vw);
  padding: 1.5rem;
}
```