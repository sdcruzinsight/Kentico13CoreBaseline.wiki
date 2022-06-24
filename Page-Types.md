Importing the [Baseline_Generics.1.0.0.zip](https://github.com/HBSTech/Kentico13CoreBaseline/blob/master/Baseline_Generics.1.0.0.zip) file into the `Sites` -> `Import Site Or Objects` will provide you with the Baseline's page types.  Here's a list of what they are and what they are for.

* **Generic.Home**: Default Home Page
* **Generic.Header**: Page Builder controlled Header, should be found at /MasterPage/Header
* **Generic.Footer**: Page Builder controlled Footer, should be found at /MasterPage/Footer
* **Generic.Navigation**: Main Navigation element, should be found under /MasterPage/Navigation
* **Generic.BasicPage**: Simple Page Builder Page
* **Generic.Folder**: Folder page type, has Navigation Redirect feature enabled and will be included as part of the Page Url Generation.
* **Generic.Search**: Search Page 
* **Generic.TabParent**: Sample page that can have Page Builder editable Generic.Tabs below it.
* **Generic.Tab**: Page Builder enabled page that has its content rendered on the Generic.TabParent
* **Generic.File**: File page type, renders the given file as a download when accessed.
* **Generic.ShareableContent**: Page Builder widget zone that can be pulled into any page using the `Shareable Content` Widget.
* **Generic.Account**: Account-related pages, has page templates for each of the Account management features.  See [Account Management](https://github.com/HBSTech/Kentico13CoreBaseline/wiki/Account-Management) for more information
* **Generic.BaseInheritedPage**: Has SEO and Navigation fields, inherit this for pages you wish to leverage these features.
* **Generic.RedirectOnlyInheritedPage**: Has fields for Navigation fields, inherit this for pages you wish to have only the navigation feature included.
* **Generic.Product**: Basic Product page type
* **Generic.Ecommerce**: If you wish to do eCommerce, and install the nuget package [HBS.Ecommerce](https://www.nuget.org/packages/HBS.Kentico.Ecommerce/) package, this page type will show the page templates for the various eCommerce page templates.