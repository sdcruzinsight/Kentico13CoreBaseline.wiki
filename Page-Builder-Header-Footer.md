While editing the header / footer is often rare, it is something that editors may want control over.  The Baseline has a `Generic.Header` and `Generic.Footer` page types which contain a widget zone, that is rendered out in the header / footer through the `PartialWidgetPage` tool.

By default, the [_Layout](https://github.com/HBSTech/Kentico13CoreBaseline/blob/838a54650d0a5702222f688dcd8fc391adaa706f/MVC/MVC/Views/Shared/_Layout.cshtml#L43) it looks to the `/MasterPage/Header` and `/MasterPage/Footer` locations for these pages.

You can use `Bootstrap Layout Tool` to easily create columns and make lists for footer areas, and localize as needed.