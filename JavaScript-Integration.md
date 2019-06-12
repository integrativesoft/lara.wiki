## Overview

One of the main reasons to execute JavaScript is to include 3rd party tools and libraries already available. This can range from simple things like a 'photo gallery' to more advanced apps like 'Google Maps'.

## Include JavaScript in web pages

There are different ways to include and execute JavaScript from Lara:

- Include in your document a <script> tag that references a JavaScript file
- Include your JavaScript code directly into your document JavaScript code
- Call `context.JSBridge.Submit(javaScriptCode)` from your C# code

To use Lara to host your own JavaScript files, check out [[Publishing files]].

The `JSBridge.Submit` method receives a string with code and passes it to the client to execute:
- The client executes the code after the server has finished processing the event that yielded the `Submit` call.
- If there is more than one JSBridge.Submit call, they will be executed in the order that they were created.

For more information about inserting JavaScript into HTML documents, check this [page](https://stackoverflow.com/questions/13739568/how-do-i-link-a-javascript-file-to-a-html-file).

## Trigger server-side events from JavaScript

As of version 0.4.8, it's possible to trigger server-side events from the client in JavaScript by calling `LaraUI.sendMessage(...)`. This function receives an object with the following specification:
```typescript
export interface MessageOptions {
    key: string;         // string that identifies the event
    data?: string;       // optional data string
    block?: boolean;     // optional: block the UI while sending?
    blockElementId?: string;    // optional: when blocking, block only a specific element
    blockHtml?: string;         // optional: override HTML shown when blocking
}
```
In order to listen on the server to these custom events, we register them with the method `context.JSBridge.OnMessage`.

Here is an example of a page that includes a button, and the button triggers a custom event:
```csharp
class MyMessagePage : IPage
{
    public string Received { get; private set; }

    public Task OnGet(IPageContext context)
    {
        var button = Element.Create("button", "mybutton");
        var text = new TextNode("test message");
        button.AppendChild(text);
        button.SetAttribute("onclick",
            "LaraUI.sendMessage( { key: 'hello', data: 'mydata' } );");
        context.Document.Body.AppendChild(button);
        context.JSBridge.OnMessage("hello", app =>
        {
            Received = app.JSBridge.EventData;
            return Task.CompletedTask;
        });
        return Task.CompletedTask;
    }
}
```
