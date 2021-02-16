It's possible to access the `Document` object that represents the user's page.

```csharp
using Integrative.Lara;

internal class DocumentContextExample : WebComponent
{
    const string IconId = "MyIconElement";

    public DocumentContextExample()
    {
        ShadowRoot.Children = new Element[]
        {
            new HtmlDivElement
            {
                InnerText = "Check the icon of this webpage"
            }
        };
    }

    protected override void OnConnect() // our component is placed on Document
    {
        base.OnConnect();
        var icon = Document.GetElementById(IconId);
        if (icon != null) return;
        Document.Head.AppendChild(new HtmlLinkElement
        {
            Id = IconId,
            Rel = "icon",
            HRef = "https://stackoverflow.com/favicon.ico",
        });
    }
}
```

When a component is created, the Document property is initially null. It becomes non-null when the element is placed on a document.
