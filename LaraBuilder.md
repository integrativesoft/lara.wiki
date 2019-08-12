The `LaraBuilder` class is a class designed to build node trees more easily. The resulting code mimics the indented structure of an HTML or XML document. Here is an example from the sample app provided:

```csharp
namespace SampleProject
{
    [LaraPage(PageAddress)]
    class LaraBuilderExample : IPage
    {
        public const string PageAddress = "/builderexample";

        public Task OnGet()
        {
            var document = LaraUI.Page.Document;
            SampleAppBootstrap.AppendTo(document.Head);
            var builder = new LaraBuilder(document.Body);
            builder.Push("div", "container")
                .Push("table", "table table-hover")
                    .Push("thead", "thead-light")
                        .Push("tr")
                            .Push("th")
                                .Attribute("scope", "col")
                                .AddTextNode("First name")
                            .Pop()
                            .Push("th")
                                .Attribute("scope", "col")
                                .AddTextNode("Last name")
                            .Pop()
                        .Pop()
                        .Push("tbody")
                            .Push("tr")
                                .Push("td").AddTextNode("John").Pop()
                                .Push("td").AddTextNode("Jones").Pop()
                            .Pop()
                            .Push("tr")
                                .Push("td").AddTextNode("Amy").Pop()
                                .Push("td").AddTextNode("Smith").Pop()
                            .Pop()
                        .Pop()
                    .Pop()
                .Pop()
            .Pop();
            return Task.CompletedTask;
        }
    }
}
```

Notice the following:
- The `LaraBuilder` constructor receives an element to use as starting point.
- The `Push` method starts a new element inside the current one, and the `Pop` method moves back to the parent.
- The methods return the builder itself, and this allows to chain them in sequence.

The main methods available are:
- `Push`, `Pop` to begin/finish a new nested element.
- `Attribute`, `AddTextNode`, `AddClass`, `RemoveClass`, `ToggleClass` to edit element's properties
- `On` to write code for events
- `Bind`, `BindAttribute`, `BindInnerText`, `BindChildren` to bind properties to models (see 'reactive programming' page).




