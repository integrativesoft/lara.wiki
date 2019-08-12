## Overview

Note: This page covers the basic building blocks for building a document tree. There are more tools available, particularly the [[LaraBuilder]] class, [[Reactive programming]] for binding properties, and [[Web Components]] for modularity.

Consider the following code:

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

Initially, the Document includes only the minimum nodes required for an empty page. Then the document is edited by populating its tree with nodes.

## Node structure

There are two types of nodes that can be created:
- Element nodes
- Text nodes

In the example, the document's `body` element contains a `button` element:

```csharp
context.Document.Body.AppendChild(button);
```

Nodes hold a reference to their corresponding `ParentElement` and `Document`.

and the button contains a text node:

```csharp
var text = new TextNode { Data = "Click me" };
button.AppendChild(text);
```

## Creating nodes

The class Element is abstract, and elements can be created by calling the static Create method:

`var button = Element.Create("button");`

Some common elements have their corresponding class, such that the the following line is equivalent to the former:

`var button = new Button();`

## Other DOM operations

The Element class has the following methods:

- `InsertAfter` and `InsertBefore` to insert a node before or after another child node
- `Children` to iterate over child nodes
- `DescendsFrom` to check whether a node descends from a given element
- Global attribute properties, such as `Id`, `Class`, `Title`, ... (more)
- `SetAttribute`, `GetAttribute`, `HasAttribute`, `RemoveAttribute` for editing element attributes
- `SetFlagAttribute` and `GetFlagAttribute` to handle boolean, value-less attributes
 