To create a sample application:
- Create a new Console project in .NET Core or .NET Framework
- Add the NuGet package Integrative.Lara
- In the program.cs file, paste the following code:

Lara uses asynchronous programming. If you're new to async/await, there is a quick guide [here](https://medium.com/@pablocarbonell/c-asynchronous-quick-guide-e8f6e365364e).

```csharp
using Integrative.Lara;
using Microsoft.AspNetCore.Hosting;
using System;
using System.Threading.Tasks;

namespace SampleProject
{
    class Program
    {
        static async Task Main()
        {
            using var app = new Application();
            await app.Start(new StartServerOptions
            {
                Mode = ApplicationMode.BrowserApp,   // launches web browser and terminates when closed
                PublishAssembliesOnStart = true,     // searches for classes with 'Lara' attributes
            });
            await app.WaitForShutdown();
        }
    }

    [LaraPage(Address = "/")]
    class MyPage : IPage
    {
        int counter = 0;

        public Task OnGet()
        {
            var button = Element.Create("button");
            button.SetInnerText("Click me");
            button.On("click", () =>
            {
                counter++;
                button.SetInnerText($"Clicked {counter} times");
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
- The statement `button.On` associates code to an event.
