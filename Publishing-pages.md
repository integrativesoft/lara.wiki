Once you have created your own MyPage class that implements IPage, the page needs to become available on some URL for end users to fetch.

The method to do so is `Publish` and the syntax is the following:

```csharp
Publish(string path, Func<IPage> pageFactory)
```

For example, consider the following code.

```csharp
LaraUI.Publish('/about', () => new MyAboutPage());
```

The line above will associate each request on the address `'/about'` with a new instance of the `MyAboutPage`.
- If a user opens two tabs on the same page, each of these will be served by a different instance of `MyAboutPage`.
- All subsequent events within each tab will remain under the same instance of `MyAboutPage`.
