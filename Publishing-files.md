Overview
--------

Some of the content on web pages is static content, such as images or stylesheet files.

There are 3 possible approaches to publish static files:
- Using the `PublishFile` method to host static content through Lara.
- Using your own ASP.NET Core server to serve static files.
- Using Content Delivery Networks (CDN) providers.

Approach 1: Static content in Lara
----------------------------------

The syntax for publishing static content through Lara is the following:

```csharp
app.PublishFile(string address, StaticContent content);
```

Example:
```sharp
using var app = new Application(); // our 'app' instance at the beginning
[...]
var bytes = File.ReadAllBytes("Background.jpg");
var content = new StaticContent(bytes, ContentTypes.ImageJpeg);
app.PublishFile('/background.jpg', content);
```
When you publish with Lara, Lara will automatically:
- Generate an eTag for caching and use the corresponding HTTP headers.
- Verify if there are any gains from compression and if so, compress and transmit the files compressed. The compression attempt is done only once when creating the instance of `StaticContent`.

Approach 2: Static content in ASP.NET Core
------------------------------------------
This approach fits a scenario where your web server is hosted with ASP.NET Core, and Lara runs inside it as one more service. In this case, there is nothing that needs to be done on Lara.

Approach 3: Static content with CDN
-----------------------------------
Content Delivery Networks make the files available on a worldwide network of servers, and each request is served by a geographically nearby server. This ensures a low latency and very high availability, while also reducing the load on your application server.

CDNs allow you to either upload the files directly to them, or configure some mapping where they keep their copies updated by looking up copies that you are hosting. In that case, this approach can be used in combination with the other two (i.e. you host the files on your application server for the CDN to look them up, and the rest of the world downloads from the CDN).



