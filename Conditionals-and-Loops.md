We can toggle the presence of an element with the `Render` boolean property:

```csharp
    internal class MyComponent : WebComponent
    {
        private bool _showText;
        public bool ShowText { get => _showText; set => SetProperty(ref _showText, value); }

        public MyComponent()
        {
            ShadowRoot.Children = new Node[]
            {
                new HtmlDivElement
                {
                    InnerText = "Hello!",
                }
                .Bind(this, x => x.Render = ShowText) // We set the Render property here
            };
        }
    }
```

And dynamically generate an element's children out of an observable collection:

```csharp
    internal class MyList : WebComponent
    {
        public ObservableCollection<string> Names { get; }
            = new ObservableCollection<string>();

        public MyList()
        {
            ShadowRoot.BindChildren(Names, CreateRow);
            Names.Add("Mike");
            Names.Add("Elsa");
        }

        private Element CreateRow(string name)
        {
            return new HtmlDivElement
            {
                InnerText = name,
            };
        }
    }
```