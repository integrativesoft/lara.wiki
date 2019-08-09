Lara has built-in support for reactive programming.

The following lines illustrate what reactive programming means in Lara:

```csharp
// simple assignment: copies the value once when executed
nameInput.SetAttribute("value", myData.Name);

// reactive assignment: copies the value once, and again whenever the value changes
nameInput.BindAttribute("value", myData, x => x.Name);

```

Lara relies on .NET's framework interface `INotifyPropertyChanged` to detect changes in the source data. To automate property change notifications, Lara provides the class `BindableBase` to inherit from. Here is an example:

```csharp
class SimpleData : BindableBase
{
    int _counter;

    public int Counter
    {
        get => _counter;
        set => SetProperty(ref _counter, value);  // raises event for modified property
    }
}
```

Elements offer the following methods to bind to models:
- `Bind`: allows to specify a generic action to execute whenever the model is modified.
- `BindAttribute`: assign a property to an attribute
- `UnbindAttribute`: remove bindings for an attribute
- `BindInnerText`: assign a property as the element's inner text (i.e. a child text node is created)
- `UnbindInnerText`: removes bindings for inner text
- `BindChildren`: populates the list of child elements based on an observable collection
- `UnbindChildren`: removes bindings for children
- `UnbindAll`: removes all bindings for the element.

The `LaraBuilder` class has its corresponding binding methods.

The following files have examples of Reactive programming:

- [Simple counter example](https://github.com/integrativesoft/lara/blob/master/src/SampleProject/ReactiveSimplePage.cs)
- [List of objects example](https://github.com/integrativesoft/lara/blob/master/src/SampleProject/RactiveCollectionPage.cs)
- [Model feed example](https://github.com/integrativesoft/lara/blob/master/src/SampleProject/ReactiveFeedPage.cs)

These are available to execute in the [SampleProject](https://github.com/integrativesoft/lara/tree/master/src/SampleProject) project.