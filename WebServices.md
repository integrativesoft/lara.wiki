## Web Services

Web Services are created by implementing the interface `IWebService`:

```csharp
public interface IWebService
{
    Task<string> Execute(IWebServiceContext context);
}
```

And published with the method `LaraUI.Publish()`. Example:

```csharp
LaraUI.Publish(new WebServiceContent
{
    Address = Address,
    Method = "GET",
    Factory = () => new MyWebService()
});
```
