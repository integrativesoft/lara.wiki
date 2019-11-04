Consider our sample code:

```csharp
[LaraPage(Address = "/")]
class MyPage : IPage
{
    int counter = 0;

    public Task OnGet()
    {
        var button = Element.Create("button");
        button.InnerText = "Click me";
        button.On("click", () =>
        {
            counter++;
            button.InnerText = $"Clicked {counter} times";
            return Task.CompletedTask;
        });
        LaraUI.Page.Document.Body.AppendChild(button);
        return Task.CompletedTask;
    }
}
```

The method `On` associates code with an event of an element. The syntax is the following:

```csharp
// bind with default settings
On(string eventName, Func<Task> handler)

// bind with options
On(EventSettings settings)
```

If you are new to async/await programming, check out this quick [tutorial](https://medium.com/@pablocarbonell/c-asynchronous-quick-guide-e8f6e365364e).

A list of events available can be found [here](https://www.w3schools.com/tags/ref_eventattributes.asp).

