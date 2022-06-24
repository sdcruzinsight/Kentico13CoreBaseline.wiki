# General Purpose Services
* **[IUrlResolver](https://github.com/HBSTech/Kentico13CoreBaseline/blob/master/MVC/MVC.Models/Services/Interfaces/IUrlResolver.cs)**: Resolves relative and absolute Urls, handling removal of the `~` symbol.  You should use this to resolve all Urls from your repositories so Urls passed from your Interface methods are clean.
* **[ILogger](https://github.com/HBSTech/Kentico13CoreBaseline/blob/master/MVC/MVC.Models/Services/Interfaces/ILogger.cs)**: Non-Xperience Logging service, by default resolves to the `IEventLogService` interface with Xperience.
* **[IRoleService](https://github.com/HBSTech/Kentico13CoreBaseline/blob/master/MVC/MVC.Models/Services/Interfaces/IRoleService.cs)**: Methods for User Role Management, such as Setting a user to a role or removing them.


# Feature Specific Services
* **[IUserService](https://github.com/HBSTech/Kentico13CoreBaseline/blob/master/MVC/MVC.Libraries/Services/Interfaces/IUserService.cs)**: Methods used in the Account features.
* **[IModelStateService](https://github.com/HBSTech/Kentico13CoreBaseline/blob/master/MVC/MVC.Libraries/Services/Interfaces/IModelStateService.cs)**: Use in ModelState / ViewModel rehydration in `Post-RedirectGet` architecture, used in the `<vc:import-model-state/>` view component.