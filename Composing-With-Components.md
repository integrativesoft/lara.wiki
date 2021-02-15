The component system is an abstraction that allows to build large applications out of smaller, concise building blocks.

The following example reuses a component inside another:

```csharp
using Integrative.Lara;

internal class ComposingComponent : WebComponent
{
    public ComposingComponent()  // parent component
    {
        ShadowRoot.Children = new Element[]
        {
            new ItemComponent { Name = "Sara" },
            new ItemComponent { Name = "Mike" },
            new ItemComponent { Name = "Tom" },
        };
    }
}

internal class ItemComponent : WebComponent  // child component
{
    private string _name;
    public string Name { get => _name; set => SetProperty(ref _name, value); }

    public ItemComponent()
    {
        ShadowRoot.Children = new Element[]
        {
            new HtmlDivElement
            {
                Children = new Element[]
                {
                    new HtmlTableCellElement()
                        .Bind(this, x => x.InnerText = Name),
                }
            }
        };
    }
}
```

It is also possible to "pass" the children to a component, by using the `Slot` element.

The following example renders a text inside a red rectangle:

```csharp
using Integrative.Lara;

internal class RedBoxExample : WebComponent
{
    public RedBoxExample()
    {
        ShadowRoot.Children = new Element[]
        {
            new RedBoxComponent
            {
                Children = new Element[]
                {
                    new HtmlDivElement
                    {
                        InnerText = "Hello!",
                    }
                }
            }
        };
    }
}

internal class RedBoxComponent : WebComponent
{
    public RedBoxComponent()
    {
        ShadowRoot.Children = new Element[]
        {
            new HtmlDivElement
            {
                Style = "border: solid 3px red",
                Children = new Element[]
                {
                    new Slot(),
                }
            }
        };
    }
}
```



