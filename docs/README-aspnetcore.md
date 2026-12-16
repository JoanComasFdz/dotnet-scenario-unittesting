# Asp .NET Core Scenario Unit Testing

Based on the ScenarioUnitTesting, allows to instantiate a `Controller` (which won't be possilble with the `Scenario` class because of [BindingInfo](https://github.com/AutoFixture/AutoFixture/issues/1141])), just use the `ControllerScenario` instead.

Additionally, it has a `ControllerContext` property exposed to arrange it.

Finally, it makes sure that any `DbContext` uses an in-memory database, so that you don't have to arrange nor fake it to avoid a real database connection.

## Which version should I use?
The major version of the package matches the .NET version it targets:

| Your project targets | Use package version |
|---|---|
| .NET 8 | 8.x |
| .NET 9 | 9.x |
| .NET 10 | 10.x |
| .NET 11 | 11.x |

Versions 1.x target .NET 8 with older dependencies.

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