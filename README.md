# OktaSSOHybrid
Allows login/password check through OKTA as well as federated users through OKTA to do SSO

To incorporate SSO for federated users into your ASP.NET Web Forms application using Okta, while maintaining support for internal AD/Microsoft Online users and external Okta group users, you’ll need to transition from manual credential validation to a federated identity model using **OpenID Connect (OIDC)** or **SAML 2.0**. Here's a step-by-step strategy tailored to your setup:

---

### ✅ 1. **Enable Federation in Okta**
- Configure **Identity Providers (IdPs)** in Okta for:
  - **Internal users**: via AD FS or Microsoft Entra ID (formerly Azure AD)
  - **Other company apps**: via SAML or OIDC federation
- Use **Okta’s IdP Discovery** feature to route users based on domain or context.

---

### 🔐 2. **Convert Your App to Use OIDC or SAML**
- Replace your login page with a **redirect-based flow**:
  - Use **OIDC Authorization Code Flow** for modern apps.
  - Alternatively, use **SAML 2.0** if your company’s IdPs are SAML-based.
- Use Okta’s ASP.NET integrations:
  - [Okta ASP.NET SDK](https://github.com/okta/okta-aspnet)
  - [Okta SAML Toolkit for ASP.NET](https://github.com/okta/samples-dotnet/tree/master/saml)

---

### 🧭 3. **Configure Okta Application**
- In Okta Admin Console:
  - Create a **Web Application** with OIDC or SAML.
  - Assign internal users via **AD/Microsoft Online federation**.
  - Assign external users via **Okta groups**.
- Set up **group-based authorization**:
  - Use Okta claims to pass group membership.
  - Map these to roles/permissions in your app.

---

### 🧾 4. **Update Your ASP.NET Web Forms App**
- Use middleware (e.g., `OpenIdConnectAuthenticationModule`) to handle token validation.
- On successful login:
  - Extract user identity from token claims.
  - Check if the user has permission in your app (e.g., via DB lookup or role mapping).
- Remove the manual username/password validation logic.

---

### 🧠 5. **Handle Authorization**
- Maintain a **local user permission store** (e.g., SQL table) to check if federated users are allowed access.
- Use Okta’s **custom claims** or **groups** to enrich tokens with user roles.

---

### 🧪 6. **Test Across Scenarios**
- Internal AD users via Microsoft Online
- External Okta group users
- Federated users from other apps
- Ensure fallback and error handling for unauthorized users

---

### 🛡️ 7. **Security and Compliance**
- Ensure HTTPS is enforced.
- Validate tokens using Okta’s public keys.
- Implement session timeout and token refresh logic.

---

Would you like a sample Web.config and code snippet to show how to wire up OIDC in ASP.NET Web Forms? Or a flow diagram to visualize the login paths?

Great! Here's how you can integrate **OIDC-based SSO** into your ASP.NET Web Forms application using Okta. This approach replaces your manual login page with a secure redirect flow that supports federated identity providers.

---

## 🔧 Step-by-Step OIDC Integration

### 1. **Install Required Packages**
Use NuGet to install the necessary middleware:

```bash
Install-Package Microsoft.Owin.Security.OpenIdConnect
Install-Package Microsoft.Owin.Host.SystemWeb
Install-Package Microsoft.Owin.Security.Cookies
```

---

### 2. **Configure OWIN Startup**

Create a `Startup.cs` file in your project root:

```csharp
using Microsoft.Owin;
using Microsoft.Owin.Security.Cookies;
using Microsoft.Owin.Security.OpenIdConnect;
using Owin;
using System.Configuration;

[assembly: OwinStartup(typeof(MyApp.Startup))]

namespace MyApp
{
    public class Startup
    {
        public void Configuration(IAppBuilder app)
        {
            app.SetDefaultSignInAsAuthenticationType(CookieAuthenticationDefaults.AuthenticationType);

            app.UseCookieAuthentication(new CookieAuthenticationOptions());

            app.UseOpenIdConnectAuthentication(new OpenIdConnectAuthenticationOptions
            {
                ClientId = ConfigurationManager.AppSettings["okta:ClientId"],
                Authority = ConfigurationManager.AppSettings["okta:Authority"],
                RedirectUri = ConfigurationManager.AppSettings["okta:RedirectUri"],
                ResponseType = "code",
                Scope = "openid profile email",
                PostLogoutRedirectUri = ConfigurationManager.AppSettings["okta:PostLogoutRedirectUri"],
                TokenValidationParameters = new System.IdentityModel.Tokens.TokenValidationParameters
                {
                    NameClaimType = "name"
                }
            });
        }
    }
}
```

---

### 3. **Update `Web.config`**

Add your Okta settings:

```xml
<appSettings>
  <add key="okta:ClientId" value="YOUR_CLIENT_ID" />
  <add key="okta:Authority" value="https://YOUR_OKTA_DOMAIN/oauth2/default" />
  <add key="okta:RedirectUri" value="https://yourapp.com/authorization-code/callback" />
  <add key="okta:PostLogoutRedirectUri" value="https://yourapp.com/" />
</appSettings>
```

---

### 4. **Protect Your Pages**

In your `Page_Load` or `Global.asax.cs`, check for authentication:

```csharp
protected void Application_PostAuthenticateRequest(object sender, EventArgs e)
{
    if (!HttpContext.Current.User.Identity.IsAuthenticated)
    {
        HttpContext.Current.Response.Redirect("/Account/Login");
    }
}
```

Or use `[Authorize]` attributes if you’re mixing with MVC.

---

### 5. **Handle Callback and Claims**

Create a page or handler for `/authorization-code/callback` to process the token and extract user info. Okta will redirect here after login.

You can access claims like this:

```csharp
var claimsIdentity = (ClaimsIdentity)User.Identity;
var email = claimsIdentity.FindFirst(ClaimTypes.Email)?.Value;
var name = claimsIdentity.FindFirst("name")?.Value;
```

Use these to check if the user has permission in your app.

---

### ✅ Optional: Group-Based Authorization

If you want to authorize based on Okta groups:

- Add `groups` to the `scope` or configure custom claims in Okta.
- Parse them from the token and map to your app roles.

---

Would you like a visual flow diagram for this login process or a sample callback handler to complete the flow?

Excellent follow-up, Ashish. Let's break this into two parts: **why the callback handler is needed**, and then a **sample implementation** plus a **visual flow diagram**.

---

## 🧠 Why You Need a Callback Handler

In an **OIDC Authorization Code Flow**, the callback handler is essential because:

- ✅ It receives the **authorization code** from Okta after the user successfully authenticates.
- 🔐 It exchanges that code for **ID tokens and access tokens** via a secure backchannel.
- 🧾 It validates the tokens and extracts **user claims** (like email, name, groups).
- 🔄 It establishes a **local session** in your app (e.g., sets cookies, maps roles).
- 🚫 Without it, your app wouldn't know who the user is or whether they’re authorized.

Think of it as the bridge between Okta’s identity and your app’s authorization logic.

---

## 🧪 Sample Callback Handler (ASP.NET Web Forms)

Create a page like `AuthorizationCallback.aspx`:

```csharp
using System;
using System.Security.Claims;
using Microsoft.IdentityModel.Protocols.OpenIdConnect;
using Microsoft.Owin.Security;
using Microsoft.Owin.Security.OpenIdConnect;

public partial class AuthorizationCallback : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
        if (!Request.IsAuthenticated)
        {
            HttpContext.Current.GetOwinContext().Authentication.Challenge(
                new AuthenticationProperties { RedirectUri = "/" },
                OpenIdConnectAuthenticationDefaults.AuthenticationType);
        }
        else
        {
            var identity = (ClaimsIdentity)User.Identity;
            var email = identity.FindFirst(ClaimTypes.Email)?.Value;
            var name = identity.FindFirst("name")?.Value;
            var groups = identity.FindAll("groups");

            // Check if user has permission in your app
            if (UserHasAccess(email))
            {
                // Proceed to app
                Response.Redirect("~/Home.aspx");
            }
            else
            {
                Response.Redirect("~/AccessDenied.aspx");
            }
        }
    }

    private bool UserHasAccess(string email)
    {
        // Replace with DB or role check
        return YourPermissionService.IsAuthorized(email);
    }
}
```

---

## 🔁 Visual Flow Diagram: OIDC SSO with Okta

Here’s a simplified flow:

```
+------------------+       +------------+       +------------------+
|  User Browser    | <---> |   Okta IdP | <---> | Federated IdP(s) |
+------------------+       +------------+       +------------------+
        |                        |                       |
        |--- Access App -------->|                       |
        |                        |--- Redirect ---------->|
        |                        |<-- Auth Success -------|
        |<-- Redirect with Code--|                       |
        |--- Callback Handler -->|                       |
        |                        |--- Token Exchange ---->|
        |<-- ID Token & Claims --|                       |
        |--- Session Created ---->                       |
        |--- Access Granted ---->                       |
```

---

Would you like me to sketch out a modular `UserHasAccess` implementation that maps Okta claims to your internal permission model? Or help you wire this into your existing Web Forms login flow?



To wire Okta OIDC SSO into your existing ASP.NET Web Forms login flow, follow these steps:

1. Replace Manual Login with OIDC Redirect

Instead of validating username and password via Okta API, redirect users to Okta for authentication:

protected void Page_Load(object sender, EventArgs e)
{
    if (!Request.IsAuthenticated)
    {
        HttpContext.Current.GetOwinContext().Authentication.Challenge(
            new AuthenticationProperties { RedirectUri = "/AuthorizationCallback.aspx" },
            OpenIdConnectAuthenticationDefaults.AuthenticationType);
    }
}

2. Create AuthorizationCallback.aspx

This page handles the response from Okta and establishes a session:

protected void Page_Load(object sender, EventArgs e)
{
    if (Request.IsAuthenticated)
    {
        var identity = (ClaimsIdentity)User.Identity;
        var email = identity.FindFirst(ClaimTypes.Email)?.Value;
        var name = identity.FindFirst("name")?.Value;

        if (UserHasAccess(email))
        {
            FormsAuthentication.SetAuthCookie(email, false);
            Response.Redirect("~/Home.aspx");
        }
        else
        {
            Response.Redirect("~/AccessDenied.aspx");
        }
    }
}

private bool UserHasAccess(string email)
{
    // Replace with your permission logic
    return YourPermissionService.IsAuthorized(email);
}

3. Update Web.config

Add Okta settings:

<appSettings>
  <add key="okta:ClientId" value="YOUR_CLIENT_ID" />
  <add key="okta:Authority" value="https://YOUR_OKTA_DOMAIN/oauth2/default" />
  <add key="okta:RedirectUri" value="https://yourapp.com/AuthorizationCallback.aspx" />
  <add key="okta:PostLogoutRedirectUri" value="https://yourapp.com/" />
</appSettings>

4. Configure OWIN Startup

Create Startup.cs:

public class Startup
{
    public void Configuration(IAppBuilder app)
    {
        app.SetDefaultSignInAsAuthenticationType(CookieAuthenticationDefaults.AuthenticationType);
        app.UseCookieAuthentication(new CookieAuthenticationOptions());

        app.UseOpenIdConnectAuthentication(new OpenIdConnectAuthenticationOptions
        {
            ClientId = ConfigurationManager.AppSettings["okta:ClientId"],
            Authority = ConfigurationManager.AppSettings["okta:Authority"],
            RedirectUri = ConfigurationManager.AppSettings["okta:RedirectUri"],
            ResponseType = "code",
            Scope = "openid profile email",
            PostLogoutRedirectUri = ConfigurationManager.AppSettings["okta:PostLogoutRedirectUri"],
            TokenValidationParameters = new TokenValidationParameters
            {
                NameClaimType = "name"
            }
        });
    }
}

This setup replaces your login page with Okta SSO, validates users via federated identity, and checks permissions locally before granting access.

ve suggested a full integration plan to wire Okta OIDC SSO into your existing Web Forms login flow. It replaces manual credential validation with a secure redirect to Okta, handles token exchange in a callback page, and checks user permissions before granting access. Let me know if you'd like help mapping Okta groups to internal roles or refactoring your legacy login logic.

To wire Okta OIDC SSO into your existing ASP.NET Web Forms login flow, follow these steps:

1. Replace Manual Login with OIDC Redirect (for Federated Users)

Instead of validating username and password via Okta API, redirect federated users to Okta for authentication:

protected void Page_Load(object sender, EventArgs e)
{
    if (!Request.IsAuthenticated && IsFederatedUser())
    {
        HttpContext.Current.GetOwinContext().Authentication.Challenge(
            new AuthenticationProperties { RedirectUri = "/AuthorizationCallback.aspx" },
            OpenIdConnectAuthenticationDefaults.AuthenticationType);
    }
}

private bool IsFederatedUser()
{
    // Add logic to determine if user should use SSO (e.g., based on domain or query param)
    return Request.QueryString["sso"] == "true";
}

2. Create AuthorizationCallback.aspx

This page handles the response from Okta and establishes a session:

protected void Page_Load(object sender, EventArgs e)
{
    if (Request.IsAuthenticated)
    {
        var identity = (ClaimsIdentity)User.Identity;
        var email = identity.FindFirst(ClaimTypes.Email)?.Value;
        var name = identity.FindFirst("name")?.Value;

        if (UserHasAccess(email))
        {
            FormsAuthentication.SetAuthCookie(email, false);
            Response.Redirect("~/Home.aspx");
        }
        else
        {
            Response.Redirect("~/AccessDenied.aspx");
        }
    }
}

private bool UserHasAccess(string email)
{
    // Replace with your permission logic
    return YourPermissionService.IsAuthorized(email);
}

3. Update Web.config

Add Okta settings:

<appSettings>
  <add key="okta:ClientId" value="YOUR_CLIENT_ID" />
  <add key="okta:Authority" value="https://YOUR_OKTA_DOMAIN/oauth2/default" />
  <add key="okta:RedirectUri" value="https://yourapp.com/AuthorizationCallback.aspx" />
  <add key="okta:PostLogoutRedirectUri" value="https://yourapp.com/" />
</appSettings>

4. Configure OWIN Startup

Create Startup.cs:

public class Startup
{
    public void Configuration(IAppBuilder app)
    {
        app.SetDefaultSignInAsAuthenticationType(CookieAuthenticationDefaults.AuthenticationType);
        app.UseCookieAuthentication(new CookieAuthenticationOptions());

        app.UseOpenIdConnectAuthentication(new OpenIdConnectAuthenticationOptions
        {
            ClientId = ConfigurationManager.AppSettings["okta:ClientId"],
            Authority = ConfigurationManager.AppSettings["okta:Authority"],
            RedirectUri = ConfigurationManager.AppSettings["okta:RedirectUri"],
            ResponseType = "code",
            Scope = "openid profile email",
            PostLogoutRedirectUri = ConfigurationManager.AppSettings["okta:PostLogoutRedirectUri"],
            TokenValidationParameters = new TokenValidationParameters
            {
                NameClaimType = "name"
            }
        });
    }
}

5. Preserve Manual Login for External Users

Keep your existing login page (Login.aspx) for external users who do not use SSO:

protected void btnLogin_Click(object sender, EventArgs e)
{
    string username = txtUsername.Text;
    string password = txtPassword.Text;

    if (OktaAuthService.ValidateCredentials(username, password))
    {
        if (UserHasAccess(username))
        {
            FormsAuthentication.SetAuthCookie(username, false);
            Response.Redirect("~/Home.aspx");
        }
        else
        {
            Response.Redirect("~/AccessDenied.aspx");
        }
    }
    else
    {
        lblError.Text = "Invalid credentials.";
    }
}

This hybrid setup supports both federated SSO users and manual login for external users, while maintaining centralized permission checks.



