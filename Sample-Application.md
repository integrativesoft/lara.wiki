To create a sample application:
- Create a new Console project in .NET Core or .NET Framework
- Add the NuGet package Integrative.Lara
- In the program.cs file, paste the following code:

```csharp
namespace SampleProject
{
    class Program
    {
        static async Task Main()
        {
            // Load classes decorated with Lara attributes.
            LaraUI.PublishAssemblies();  // alternatively, use LaraUI.Publish(..) to pick individual classes

            // Start web server.
            var host = await LaraUI.StartServer(new StartServerOptions
            {
                Port = 8181,  // alternatively, leave as 0 to assign dynamic port
                AllowLocalhostOnly = true  // accept connection from current machine only (default)
            });

            // Write address in console.
            string address = LaraUI.GetFirstURL(host);
            Console.WriteLine($"Server listening in {address}.");

            // Launch browser tab. Alternatively, comment out and direct the user to localhost:8181.
            LaraUI.LaunchBrowser(address);
            
            // Wait for termination.
            Console.WriteLine("Press Ctrl+C to terminate");
            await host.WaitForShutdownAsync();
        }
    }

    [LaraPage(Address = "/")]
    class MyPage : IPage
    {
        int counter = 0;

        public Task OnGet()
        {
            var button = Element.Create("button");
            button.AppendText("Click me");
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
}
```

Notice in the sample code above:
- The class `MyPage` represents our sample page, it implements the `IPage` interface.
- The method `OnGet` creates the HTML document by adding elements and text nodes to it.
- The method `LaraUI.PublishAssemblies` picks up classed decorated with attributes and loads them on the web server.
- The method `LaraUI.LaunchBrowser` opens a new tab in the user's default browser. Not needed if creating a website.
- The statement `button.On` associates code to a given event.
