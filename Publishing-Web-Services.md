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
    Address = "/myWS",
    Method = "GET",
    Factory = () => new MyWebService()
});
```

Web services can also be published by decorating the class with the `LaraWebService` atribute, and calling `LaraUI.PublishAssemblies()`.

Example of a JSON web service that receives X and Y in the request's body, and returns X+Y:

```csharp
using System.Net;
using System.Runtime.Serialization;
using System.Threading.Tasks;

namespace Integrative.Lara.Samples
{
    [DataContract]
    class MyRequest
    {
        [DataMember]
        public int X { get; set; }

        [DataMember]
        public int Y { get; set; }
    }

    [DataContract]
    class MyResponse
    {
        [DataMember]
        public int Total { get; set; }
    }

    class MyWebService : IWebService
    {
        public Task<string> Execute(IWebServiceContext context)
        {
            if (!LaraUI.JSON.TryParse<MyRequest>(context.RequestBody, out var request))
            {
                context.StatusCode = HttpStatusCode.BadRequest;
                return Task.FromResult(string.Empty);
            }
            var response = new MyResponse
            {
                Total = request.X + request.Y
            };
            string json = LaraUI.JSON.Stringify(response);
            return Task.FromResult(json);
        }
    }
}
```

