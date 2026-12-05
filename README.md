# example_1

A stock ASP.NET MVC 5 web application named `WebApplication1`, using ASP.NET Identity with individual user accounts.

## What it does

The solution is the default MVC 5 template with the "Individual User Accounts" authentication option. It provides:

- Home, About, and Contact pages from `HomeController`.
- Account registration, login, logout, email confirmation, password reset, external login, and two-factor flows in `AccountController` and the `Views/Account` views.
- Profile and account management actions in `ManageController` and the `Views/Manage` views.
- ASP.NET Identity 2.1 backed by Entity Framework 6.1.1 and a SQL Server LocalDB database.
- OWIN cookie authentication configured in `App_Start/Startup.Auth.cs`, including two-factor cookies.
- External login providers (Microsoft, Twitter, Facebook, Google) present but commented out with empty credentials.
- Bootstrap 3.0.0, jQuery 1.10.2, jQuery Validation, Modernizr, and Respond in `Content` and `Scripts`.

The `DefaultConnection` string in `Web.config` points to a LocalDB database file under `App_Data`:

```text
(LocalDb)\v11.0;AttachDbFilename=|DataDirectory|\aspnet-WebApplication1-20180201073232.mdf
```

`Project_Readme.html` is the unmodified template help page.

## Layout

```text
WebApplication1/
  WebApplication1.sln
  WebApplication1/
    App_Start/          routes, filters, bundles, Identity and OWIN auth
    Controllers/        Home, Account, Manage
    Models/             Identity and view models
    Views/              Razor views for Home, Account, Manage, Shared
    Content/            Bootstrap and site CSS
    Scripts/            jQuery, Bootstrap, validation, Modernizr, Respond
    Web.config
    packages.config
```

## Requirements

- Visual Studio with the ASP.NET and web development workload, or MSBuild with the web application targets
- .NET Framework 4.5
- IIS Express for the configured debug profile
- NuGet, to restore packages listed in `packages.config`

There is no `packages` directory in the repository, so packages must be restored before building.

## Build / Run

Using Visual Studio:

1. Open `WebApplication1/WebApplication1.sln`.
2. Restore NuGet packages.
3. Run the `WebApplication1` project. The project is configured to use IIS Express at `http://localhost:56510/`.

From a developer command prompt with the web targets installed:

```sh
nuget restore WebApplication1/WebApplication1.sln
msbuild WebApplication1/WebApplication1.sln
```

The first request that uses Identity creates or attaches the LocalDB database.

## Tests

There are no test projects in the repository.

## Status / Notes

The repository appears to be an unmodified MVC 5 template, with no application-specific domain code. External login providers are not enabled. The project targets .NET Framework 4.5 and ASP.NET MVC 5.2.2.

This repository includes an MIT license (`LICENSE`).
