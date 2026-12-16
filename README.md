# .NET Scenario Unit Testing ![JoanComas.ScenarioUnitTesting](https://buildstats.info/nuget/JoanComas.ScenarioUnitTesting)
A very easy way to write Unit Tests in [xUnit](https://xunit.net/docs/getting-started/netcore/cmdline), leveraging [NSubstitute](https://github.com/nsubstitute/NSubstitute) and [AutoFixture](https://github.com/AutoFixture/AutoFixture), complemented with [FluentAssertions](https://fluentassertions.com/).

## Which version should I use?
The major version of the package matches the .NET version it targets:

| Your project targets | Use package version |
|---|---|
| .NET 8 | 8.x |
| .NET 9 | 9.x |
| .NET 10 | 10.x |
| .NET 11 | 11.x |

Versions 1.x target .NET 8 with older dependencies.

## Installation
Install the [JoanComas.ScenarioUnitTesting Nuget Package](https://www.nuget.org/packages/JoanComas.ScenarioUnitTesting)

### Package Manager Console
```
Install-Package JoanComas.ScenarioUnitTesting
```

### .NET Core CLI
```
dotnet add package JoanComas.ScenarioUnitTesting
```

## Usage
1. Decorate your test with `[Theory, AutoData]`.
2. Add a `Scenario<MyClass>` parameter to the test method.
3. Use the `Dependency<T>` method to get a Mock, then configure it or assert it.
4. Use the `When()` method to get the instance of the System Under Test.

Example:

```chsarp
[Theory, AutoData]
public void ExampleTest(Scenario<MyClass> scenario)
{
    scenario.Dependency<IMyInterface>().GetSomething(true).Returns(123);

    scenario.When().DoSomething();

    scenario.Dependency<IMyInterface>()
        .Received()
        .GetSomething(true);
}
```

# Asp .NET Core Scenario Unit Testing ![JoanComas.ScenarioUnitTesting.AspNetCore](https://buildstats.info/nuget/JoanComas.ScenarioUnitTesting.AspNeTCore)


Based on the ScenarioUnitTesting, allows to instantiate a `Controller` (which won't be possilble with the `Scenario` class because of [BindingInfo](https://github.com/AutoFixture/AutoFixture/issues/1141])), just use the `ControllerScenario` instead.

Additionally, it has a `ControllerContext` property exposed to arrange it.

Finally, it makes sure that any `DbContext` uses an in-memory database, so that you don't have to arrange nor fake it to avoid a real database connection.

## Installation
Install the [JoanComas.ScenarioUnitTesting.AspNetCore Nuget Package](https://www.nuget.org/packages/JoanComas.ScenarioUnitTesting.AspNetCore)


### Package Manager Console
```
Install-Package JoanComas.ScenarioUnitTesting.AspNetCore
```

### .NET Core CLI
```
dotnet add package JoanComas.ScenarioUnitTesting.AspNetCore
```

## Usage

Example:

```chsarp
[Theory, AutoData]
public void ExampleTest(ControllerScenario<MyControllerClass> scenario)
{
    scenario.Dependency<IMyInterface>().GetSomething(true).Returns(123);
    scenario.ControllerContext().HttpContext.User.Identity?.Name.Returns("User1");

    scenario.When().DoSomething();

    scenario.Dependency<IMyInterface>()
        .Received()
        .GetSomething(true);
}
```

**Important**: 
 If your Controller gets a `DbContext` injected, make sure that the types used in the `DbSets` have a primary key.

 # Contributing
- Use a feature branch to produce changes.
- Create a PR to merge back to main.

## Releasing
The .NET and the ASP .Net Core libraries can be released independently. Keep the major version equal to the targeted .NET version.

In both cases, a tag with the specified version number and suffix has to be createad in git and pushed. This will trigger a workflow and create a PR autoamtically. Approving the PR will publish a new package in nuget.org.

### NuGet publishing setup (one-time)
The publish workflows use [nuget.org Trusted Publishing](https://learn.microsoft.com/en-us/nuget/nuget-org/trusted-publishing): GitHub Actions exchanges an OIDC token for a NuGet API key that is valid for one hour, so no long-lived API key is stored in the repository.

1. On nuget.org, open your user menu → **Trusted Publishing** and add two policies, both with Repository Owner `JoanComasFdz` and Repository `dotnet-scenario-unittesting`:
   - Workflow File `nuget-publish-net.yml`
   - Workflow File `nuget-publish-aspnetcore.yaml`
2. In the GitHub repository settings, add the Actions secret `NUGET_USER` with your nuget.org **profile name** (not your email address).
3. The old `NUGET_API_KEY` secret is no longer used and can be deleted (and the key revoked on nuget.org).

### .NET version
```
> git tag vX.Y.Z-net && git push origin vX.Y.Z-net
```

### ASP .NET Core version
```
> git tag vX.Y.Z-aspnetcore && git push origin vX.Y.Z-aspnetcore
```