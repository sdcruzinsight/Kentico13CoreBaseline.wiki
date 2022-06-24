The revised baseline leverages a design pattern called [Page Template View Component](https://dev.to/seangwright/kentico-xperience-design-patterns-mvc-is-dead-long-live-ptvc-4635).  The summary is that each Kentico Xperience page must have a page template (with optional page template model, which we always include even if it's empty for easier adding of features).

These page templates then call a View Component which does the actual rendering of the content.

The Page Template View has a model including the Page and the Page Template Model, so you can use those to fill any required information into your View Component.  While you do not need to, I have kept the View Components agnostic of Kentico Xperience (easier to test).

## Easier Page Template Filtering
Filtering page templates can be a chore using the [default Page Template Filter mechanism](https://docs.xperience.io/developing-websites/page-builder-development/developing-page-templates/filtering-page-templates).  The baseline uses a nifty tool by Sean Wright called [https://github.com/wiredviews/xperience-page-template-utilities](XperienceCommunity.PageTemplateUtilities) that allows for a naming convention filtering of page templates.

Most all features in the baseline consist of a Page Template + Page Template Model + Filter, that routes to a View that calls the View Component which builds it's ViewModel and passes to the actual View.   See the [Home Feature](https://github.com/HBSTech/Kentico13CoreBaseline/tree/master/MVC/MVC/Features/Home) for example.