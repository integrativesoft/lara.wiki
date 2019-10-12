Lara has built-in support for reactive programming.

The following lines illustrate what reactive programming means in Lara:

```csharp
// simple assignment: copies the value once when executed
nameInput.SetAttribute("value", myData.Name);

// reactive assignment: copies the value once, and again whenever the value changes
nameInput.BindAttribute("value", myData, x => x.Name);

```

Here is a sample data model:

```csharp
class SimpleData : BindableBase
{
    int _counter;

    public int Counter
    {
        get => _counter;
        set => SetProperty(ref _counter, value);
    }

    public void IncreaseCounter()
    {
        Counter++;
    }
}
```

And here is a web page binding to the data model:

```csharp
[LaraPage(Address = PageAddress)]
class ReactiveSimplePage : IPage
{
    public const string PageAddress = "/reactor1";

    readonly SimpleData _data = new SimpleData();

    public Task OnGet()
    {
        var document = LaraUI.Page.Document;
        var builder = new LaraBuilder(document.Body);
        builder.Push("div", "p-2")
            .Push("span")
                .BindInnerText(_data, x => x.Counter.ToString())
            .Pop()
        .Pop()
        .Push("div", "p-2")
            .Push("button", "btn btn-primary")
                .On("click", () => _data.IncreaseCounter())
                .AppendText("increase")
            .Pop()
        .Pop();
        return Task.CompletedTask;
    }
}
```

Elements offer the following methods to bind to models:
- `Bind`: allows to specify a generic action to execute whenever the model is modified.
- `BindAttribute`: assign a property to an attribute
- `BindFlagAttribute`: assign a property to a boolean attribute
- `UnbindAttribute`: remove bindings for an attribute
- `BindInnerText`: assign a property as the element's inner text (i.e. a child text node is created)
- `UnbindInnerText`: removes bindings for inner text
- `BindToggleClass`: adds/removes an element class based on a boolean value
- `BindChildren`: populates the list of child elements based on an observable collection
- `UnbindChildren`: removes bindings for children
- `UnbindAll`: removes all bindings for the element.

The `LaraBuilder` class has its corresponding binding methods.

See examples of Reactive programming [here](https://github.com/integrativesoft/lara/tree/master/src/SampleProject/Reactive)

These are available to execute in the [SampleProject](https://github.com/integrativesoft/lara/tree/master/src/SampleProject) project.