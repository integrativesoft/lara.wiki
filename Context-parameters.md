### Page context

Consider the MyPage class from the sample:

```csharp
class MyPage : IPage
{
    int counter = 0;

    public Task OnGet()
    {
        var button = Element.Create("button");
        var text = new TextNode { Data = "Click me" };
        button.AppendChild(text);
        button.On("click", app =>
        {
            counter++;
            text.Data = $"Clicked {counter} times";
            return Task.CompletedTask;
        });
        LaraUI.Page.Document.Body.AppendChild(button);
        return Task.CompletedTask;
    }
}
```

Notice that the `OnGet` method uses the `LaraUI.Page` property. This property is local within the current asynchronous control flow (i.e. the current request on the server).

Its interface is defined as follows:

```csharp
public interface IPageContext
{
    HttpContext Http { get; }
    Document Document { get; }
    IJSBridge JSBridge { get; }
    INavigation Navigation { get; }
}

```
The 4 components of `IPageContext` are the following:
- `Http` exposes directly the [HttpContext](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.httpcontext?view=aspnetcore-2.2) class from ASP.NET Core.
- `Document` is a reference to the HTML document in memory
- `JSBridge` lets you submit JavaScript code to the client to execute
- `Navigation` exposes methods related to browser navigation

### Service context

Similarly to `LaraUI.Page`, when executing web services we have access to the `LaraUI.Service` context variable.

The property `LaraUI.Service` implements `IWebServiceContext` with the following members:

```csharp
public interface IWebServiceContext
{
    HttpContext Http { get; }
    string RequestBody { get; }
    HttpStatusCode { get; set; }
    bool TryGetSession(out Session session);
}
```

The 4 components above are the following:

- `Http` is the HttpContext variable from ASP.NET Core
- `RequestBody` returns the body of the web service's request
- `HttpStatusCode` allows to specify an HTTP status to reply to the client
- `TryGetSession` returns a Session instance for web service calls that correspond with an open browser tab
