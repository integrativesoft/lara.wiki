Lara supports developing web user interfaces under different paradigms:

### Imperative rendering (since first version)

Here you write code that is similar to vanilla JavaScript, such as `Document.Body.AppendChild(...)`.

The framework connects everything behind the scenes with AJAX/WebSockets, so that events triggered on the client execute code on the server, and these reply to the thin client runtime with a differential of changes to apply on the web page.

### Imperative rendering with web components (since around version 0.4)

The web components layer is built on top of the previous layer, and is similar to the HTML5 Web Components standard from JavaScript. As such, a web component has a "shadow root" where you place the actual elements that you'd like your component to print.

Web Components let you break down web pages into higher level reusable elements.

### Declarative rendering (newest versions)

This layer is built on top of the previous layers, and becomes more similar to popular JavaScript frameworks. Here we can set element properties, conditions for rendering, and elements' list of child elements to update automatically based on data.

The documentation will focus on this recommended approach, bringing tools from the lower layers as needed.
