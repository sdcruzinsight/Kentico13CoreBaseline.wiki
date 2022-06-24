Localization can be done in two ways:

1. Through .resx resource files
1. Through Kentico Xperience `Localization` -> `Resource Strings`

Currently, Kentico Xperience only supports Resource Strings for internal localization (forms, widget dialogues, etc), but provided no support for .Net Core's `IHtmlLocalizer`, `IStringLocalizer`, or `IViewLocalizer`.

We created a package [XperienceCommunity.Localizer](https://github.com/KenticoDevTrev/KenticoHtmlLocalizer) which adds fallback support for the baked in localizers, that if they cannot localize a string, it will look to the `Resource Strings` in Kentico Xperience to resolve.

Data Annotation Attributes are also already set to use `Resource Strings` as a fall back.

The Baseline already has this enabled.  It also has [SharedResources.resx](https://github.com/HBSTech/Kentico13CoreBaseline/blob/master/MVC/MVC/Resources/SharedResources.resx) configured for shared resource localization, and an example of [HomeViewComponent.resx](https://github.com/HBSTech/Kentico13CoreBaseline/blob/master/MVC/MVC/Features/Home/HomeViewComponent.resx) (used [here](https://github.com/HBSTech/Kentico13CoreBaseline/blob/6cad4f3a7ae7efe4b01dc5e7dab03b3d797fe9f5/MVC/MVC/Features/Home/Home.cshtml#L2)) as an example of a feature specific resource file.

# Localization Hierarchy
Translations will operate as follows:

1. Matching key in a _____.lang-Region.resx (ex: SharedResources.es-MX.resx)
1. Matching key in a _____.lang.resx (ex: SharedResources.es.resx)
1. Matching key in a _____.resx (ex: SharedResources.resx)
1. Matching `Resource String` for the specific lang-Region
1. Matching `Resource String` for the site's default language
1. Parse with `ResHelper.LocalizeString(key)` which will handle strings with localization keys nested (ex: "Hello {$ generic.world $}")

`Resource Strings` are cached per requested culture on a whole, so for each culture it will make 1 database call getting all the keys + values (defaulting to the default site culture if not defined).