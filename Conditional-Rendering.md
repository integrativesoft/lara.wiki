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