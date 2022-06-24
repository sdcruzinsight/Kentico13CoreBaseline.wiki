You can modify the [SitemapController.cs](https://github.com/HBSTech/Kentico13CoreBaseline/blob/master/MVC/MVC/Features/Sitemap/SiteMapController.cs) to adjust the sitemap generation.  This uses the `ISiteMapRepository.GetSiteMapUrlSetAsync` function to allow you to decide what pages should be included in the sitemap.

Included in the default implementation are two types of sitemap items:

1. Sitemap determined by the Navigation elements
1. Sitemap urls of any `Generic.BasicPage`

With these you can see you can generate the sitemap just by finding a normal page (using it's normal Page Url) or find urls based on a _field_ on the given found pages (such as navigation).

The routes for both /sitemap.xml and /googlesitemap.xml are both already defined in the [RouteConfig.cs](https://github.com/HBSTech/Kentico13CoreBaseline/blob/9da8b990a82b0c570d4b0d0f304a5ab3905022c5/MVC/MVC/App_Start/RouteConfig.cs#L25)
