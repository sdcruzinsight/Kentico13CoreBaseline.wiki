# External Authentication
Being able to authenticate with popular platforms can make both registration easier for your users, and possibly more secure (if they enable various Multi-Factor Authentication features with those services).

The Baseline follows [Microsoft Authentication Documentation](https://docs.microsoft.com/en-us/aspnet/core/security/authentication/social/?view=aspnetcore-6.0&tabs=visual-studio) in enabling either Google, Facebook, Twitter, or Microsoft authentication services. 

## Configuration
### Startup
To enable any of these, simply uncomment out the appropriate authentication sections in the [StartupConfig.cs](https://github.com/HBSTech/Kentico13CoreBaseline/blob/master/MVC/MVC/App_Start/StartupConfig.cs), and then add the appropriate Settings keys in your [AppSettings.json](https://github.com/HBSTech/Kentico13CoreBaseline/blob/master/MVC/MVC/appsettings.json).

```csharp
services.AddAuthentication()
                // https://docs.microsoft.com/en-us/aspnet/core/security/authentication/social/?view=aspnetcore-6.0&tabs=visual-studio
                /*.AddGoogle("Google", opt =>
                {
                    var googleAuth = Configuration.GetSection("Authentication:Google");

                    opt.ClientId = googleAuth["ClientId"];
                    opt.ClientSecret = googleAuth["ClientSecret"];
                    opt.SignInScheme = IdentityConstants.ExternalScheme;
                    opt.EventsType = typeof(SiteSettingsOauthAuthenticationEvents);
                }).AddFacebook("Facebook", opt =>
                {
                    var facebookAuth = Configuration.GetSection("Authentication:Facebook");

                    opt.AppId = facebookAuth["AppId"];
                    opt.AppSecret = facebookAuth["AppSecret"];
                    opt.SignInScheme = IdentityConstants.ExternalScheme;
                    opt.EventsType = typeof(SiteSettingsFacebookOauthAuthenticationEvents);
                }).AddTwitter(opt =>
                {
                    var twitterAuth = Configuration.GetSection("Authentication:Twitter");

                    opt.ConsumerKey = twitterAuth["APIKey"];
                    opt.ConsumerSecret = twitterAuth["APIKeySecret"];
                    opt.RetrieveUserDetails = true;
                    opt.EventsType = typeof(SiteSettingsTwitterOauthAuthenticationEvents);
                }).AddMicrosoftAccount(opt =>
                {
                    var microsoftAuth = Configuration.GetSection("Authentication:Microsoft");

                    opt.ClientId = microsoftAuth["ClientId"];
                    opt.ClientSecret = microsoftAuth["ClientSecret"];
                    opt.EventsType = typeof(SiteSettingsOauthAuthenticationEvents);
                })*/
                // Baseline Configuration of External Authentication
                .ConfigureAuthentication(config =>
                {
                    config.ExistingInternalUserBehavior = Models.Account.ExistingInternalUserBehavior.SetToExternal;
                    config.FacebookUserRoles.Add("facebook-user");

                });
```

### ConfigureAuthentication
The Baseline has an extension method to the `AuthenticationBuilder` called `ConfigureAuthentication(config => )`.  This allows you to do the following:
* Add custom roles to be applied to various external authenticated users upon registration
* determine behavior if an internal user already exists
* Enable/Disable Two Form Authentication

### Adjust Views
Feel free to adjust the [Login.cshtml](https://github.com/HBSTech/Kentico13CoreBaseline/blob/master/MVC/MVC/Features/Account/LogIn/LogIn.cshtml) view to adjust how these sign on buttons should appear.

# Two Factor Authentication
Another option to help secure your site is to enable Two Form Authentication.  The Baseline has built into it an email based token verification, and can be enabled through the `authenticationBuilder.ConfigureAuthentication` extension:

```csharp
services.AddAuthentication()
                // Baseline Configuration of External Authentication
                .ConfigureAuthentication(config =>
                {
                    config.UseTwoFormAuthentication = false;
                });
```

This normally would use the `SignInManager.TwoFactorAuthenticatorSignInAsync` method, however It was continually returning Failed, so instead the code verifies the token and manually signs in the user then.

You can follow a similar model for SNS text message codes by simply texting the code vs. emailing it (see LogInController.LogIn `                        await _userService.SendVerificationCodeEmailAsync(actualUser, token);`).

