The Froala Rich Text Editor that Kentico Xperience uses [can be configured](https://docs.xperience.io/configuring-xperience/configuring-the-environment-for-content-editors/configuring-the-rich-text-editor-for-page-builder/customizing-the-rich-text-editor-toolbar).  In the baseline, we have included that [configuration javascript](https://github.com/HBSTech/Kentico13CoreBaseline/blob/master/MVC/MVC/wwwroot/js/scripts/MyComponentsConfiguration.js) file for you to modify.

Along with basic toolbar configuration, I also include the option to make the toolbar on the froala editor always show (vs. the default behavior of selecting the text to see options), and also use a Shared Toolbar (although ***the shared toolbar feature is a little glitchy with media / url selectors***)

In the file, just adjust the two variables at the beginning:

``` javascript
(function (pageBuilder) {
    // MODIFY THESE.  Shared toolbar can be a little glitchy.  If useSharedToolbar is true, then inline toolbar will be ignored.
    var useSharedToolbar = false;
    var toolbarInline = true;
```

