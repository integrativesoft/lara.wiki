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
            Console.WriteLine("Starting...");

            // create home page
            LaraUI.Publish("/", () => new MyPage());

            // start web server
            var host = await LaraUI.StartServer();

            // write address in console
            string address = LaraUI.GetFirstURL(host);
            Console.WriteLine($"Server listening in {address}.");

            // launch browser tab
            LaraUI.LaunchBrowser(address);

            // wait for termination
            Console.WriteLine("Press Ctrl+C to terminate");
            await host.WaitForShutdownAsync();
        }
    }

    class MyPage : IPage
    {
        int counter = 0;

        public Task OnGet(IPageContext context)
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
            context.Document.Body.AppendChild(button);
            return Task.CompletedTask;
        }
    }
}
```
Notice in the sample code above:
- The class `MyPage` represents our sample page, it implements the `IPage` interface.
- The method `OnGet` creates the HTML document by adding elements and text nodes to it.
- The method `LaraUI.Publish` associates each request on the home address `/` with a new instance of `MyPage`.
- The method `LaraUI.LaunchBrowser` opens a new tab in the user's default browser. Not needed if creating a website.
- The statement `button.On` associates code to a given event.
