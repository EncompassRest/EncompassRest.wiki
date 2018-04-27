# EncompassRest
Encompass API Client Library for .NET Framework 4.5+ and .NET Standard 1.1+.

## Getting started
1. Install the [EncompassRest](https://www.nuget.org/packages/EncompassRest) Nuget package.
2. [Create an async method](#create-an-async-method) in your consuming code.
3. [Create an `EncompassRestClient` object](#create-an-encompassrestclient-object).
4. [Use `EncompassRestClient` object](#use-encompassrestclient-object) to make API calls.

### Create an async method
EncompassRest is a fully asynchronous library meaning all of it's Encompass API calls are made asynchronously to allow great performance for maximum throughput. To get started using the library you need to create an `async` method. To avoid deadlocks with async code it is recommended you **_DO NOT_** use `Task.Result` or the `Task.Wait` methods and instead implement `async` all the way from the top, e.g. `Main` or your `Controller`s actions.

#### Web apps:
```c#
public async Task<IActionResult> GetAsync()
{
    // Your async code goes here
}
```

#### Console apps:
For C#7.1 and up you should use an async `Main` method like so.

```c#
public async Task Main()
{
    // Your async code goes here
}
```

For C#7 and below you should use `Task.Run` inside of `Main` to use async methods.

```c#
public void Main()
{
    Task.Run(async () => {
        // Your async code goes here
    }).GetAwaiter().GetResult();
}
```

### Create an `EncompassRestClient` object
The `EncompassRestClient` class implements `IDisposable` so it is recommended to use a `using` statement to automatically dispose of the object.

#### From user credentials
```c#
using (var client = await EncompassRestClient.CreateFromUserCredentialsAsync(
    new ClientParameters("apiClientId", "apiClientSecret"),
    "encompassInstanceId", "encompassUserId", "encompassPassword"))
{
    // use client
}
```

#### From authorization code
```c#
using (var client = await EncompassRestClient.CreateFromAuthorizationCodeAsync(
    new ClientParameters("apiClientId", "apiClientSecret"), "redirectUri", "authorizationCode"))
{
    // use client
}
```

#### From access token
```c#
using (var client = EncompassRestClient.CreateFromAccessToken(
    new ClientParameters("apiClientId", "apiClientSecret"), "accessToken"))
{
    // use client
}
```

#### Auto-retrieve new token when expired
```c#
using (var client = await EncompassRestClient.CreateAsync(
    new ClientParameters("apiClientId", "apiClientSecret"),
    tokenCreator => tokenCreator.FromUserCredentialsAsync("encompassInstanceId", "encompassUserId", "encompassPassword")))
{
    // use client
}
```

### Use `EncompassRestClient` object
Use the various properties on `EncompassRestClient` such as `Loans`, `Schema`, `Webhook`, `Pipeline`, and `BatchUpdate` to make Encompass API calls.
