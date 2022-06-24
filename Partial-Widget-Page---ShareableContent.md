The Baseline uses our []PartialWidgetPage.Kentico.MVC(https://www.nuget.org/packages/PartialWidgetPage.Kentico.MVC/) package which allows you to switch the Page Builder Context to render out widget zones from a different page.  We have leverage that for the `Generic.ShareableContent` page type, and the `Shareable Content` widget.  

You simply create a Shareable Content page, add your widgets to it, and then on the other pages you want to include that content in, you just add the `Shareable Content` widget.

You can also reference these systems to do your own Partial Widget content.