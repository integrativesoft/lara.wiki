It's possible to use Lara as one more service within your existing ASP.NET Core web host architecture.

Example modifying the [Startup](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/startup?view=aspnetcore-2.2) class:

```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
    }

    public void Configure(IApplicationBuilder app)
    {
        app.UseLara();
    }
}
```



