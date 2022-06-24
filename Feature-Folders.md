[Feature Folders](https://docs.microsoft.com/en-us/archive/msdn-magazine/2016/september/asp-net-core-feature-slices-for-asp-net-core-mvc) are an organization structure that groups Views, Models and Controller/ViewComponent into a single folder, versus separating them into individual root folders (usually Controllers, Views, and Models).

This is accomplished through a [CustomLocationExpander](https://github.com/HBSTech/Kentico13CoreBaseline/blob/master/MVC/MVC/App_Start/CustomLocationExpander.cs), detailed out in [Dev Trev's Feature Folder](http://devtrev.com/Trev-Tips-(Blog)/January-20201/Enabling-Feature-Folders-Custom-View-Paths-in-Xp) blog article. 

This adjustment is reverse compatible with standard View routing. 

New Route paths will find Views under
/Features/{ControllerName}/{ActionName}.cshtml

There are some other hard-coded paths, and you can customize as you wish.  Many of the Views in my solution are hard-coded to ensure functionality regardless of usage of feature folder path expander.