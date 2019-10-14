Consider our sample code:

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

The following lines associate code with an event:

```csharp
        button.On("click", () =>
        {
            counter++;
            text.Data = $"Clicked {counter} times";
            return Task.CompletedTask;
        });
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

