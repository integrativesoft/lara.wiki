Lara supports developing web user interfaces under different paradigms:

### Imperative rendering (since first version)

Here you write code that is similar to vanilla JavaScript.

The server sends the client an HTML page with a thin runtime library and markers for the events the server wants to listen to. This runtime notifies the server of those events, the server executes code that modifies its local copy of a web page, and replies to the client's runtime with a list of changes to apply on the page.

The net effect is that you write code that looks similar to JavaScript but in C# and on the server.

## Imperative rendering with web components (since around version 0.4)

This layer is built on top of the previous layer, and is similar to the HTML5 Web Components standard from JavaScript. Each web component has a "shadow root" where you place the actual elements that you'd like your component to print.

Web Components let you break down web pages into higher level reusable elements.

## Declarative rendering (newest versions)

This layer is built on top of the previous layers, and becomes more similar to popular JavaScript frameworks. Here we can set element properties, conditions for rendering, and elements' list of child elements to update automatically based on data.

The documentation will focus on this recommended approach, bringing tools from the lower layers as needed.
