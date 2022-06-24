# Bootstrap
The Baseline site does not include any custom styling, but it does include Bootstrap 4, as a majority of websites and templates are built using Bootstrap.  

You aren't forced to use bootstrap mind you, but it is beneficial to use it given the default tooling.

One such tool is the [Bootstrap Layout Tool](https://github.com/KenticoDevTrev/BootstrapLayoutTool) which provides Bootstrap 4 Page Builder sections and Form Sections.  

# Page Builder Containers
The site also includes [Page Builder Containers](https://github.com/KenticoDevTrev/PageBuilderContainers) which are Xperience Admin controlled wrappers for your Page Builder widgets (as well as straight-up Html Before/After adding).  Sometimes you need to wrap a widget or rich text with a specific HTML markup or structure HTML markup, these containers allow you to do that.

To modify the containers in the Admin, log into the Xperience Admin and go to `Page Builder Containers` and create new containers.  Your widgets must either inherit the base class `PageBuilderContainers.PageBuilderWidgetProperties` / `PageBuilderContainers.PageBuilderSectionProperties` /   `PageBuilderContainers.PageBuilderWithHtmlBeforeAfterWidgetProperties`/  `PageBuilderContainers.PageBuilderWithHtmlBeforeAfterSectionProperties`.  See the github for more information.