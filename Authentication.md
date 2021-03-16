Refer to [Facebook, Google, and external provider authentication in ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/security/authentication/social/?view=aspnetcore-5.0&tabs=visual-studio)

{:toc max_level=3 }

# FaceBook

## Create the app in Facebook

* Add the Microsoft.AspNetCore.Authentication.Facebook NuGet package to the project.
* Navigate to the Facebook Developers app page and sign in. If you don't already have a Facebook account, use the Sign up for Facebook link on the login page to create one. Once you have a Facebook account, follow the instructions to register as a Facebook Developer.
* From the My Apps menu select Create App to create a new App ID.
* Fill out the form and tap the Create App ID button
* On the new App card, select Add a Product. On the Facebook Login card, click Set Up.
* The Quickstart wizard launches with Choose a Platform as the first page. Bypass the wizard for now by clicking the FaceBook Login Settings link in the menu on the lower left
* Enter your development URI with /signin-facebook appended into the Valid OAuth Redirect URIs field (for example: https://localhost:44320/signin-facebook). The Facebook authentication configured later in this tutorial will automatically handle requests at /signin-facebook route to implement the OAuth flow.
* Click Save Changes.
* Click Settings > Basic link in the left navigation.
* On this page, make a note of your App ID and your App Secret. You will add both into your ASP.NET Core application in the next section:
* When deploying the site you need to revisit the Facebook Login setup page and register a new public URI.

## Store the Facebook app ID and secret

`dotnet user-secrets set "Authentication:Facebook:AppId" "<app-id>"`

`dotnet user-secrets set "Authentication:Facebook:AppSecret" "<app-secret>"`

## Configure Facebook Authentication

services.AddAuthentication().AddFacebook(facebookOptions =>
{
    facebookOptions.AppId = Configuration["Authentication:Facebook:AppId"];
    facebookOptions.AppSecret = Configuration["Authentication:Facebook:AppSecret"];
});