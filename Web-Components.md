### Overview

** NOTE: WEB COMPONENTS ARE BEING TESTED AND NOT YET PUBLISHED IN THE LATEST NUGET PACKAGE **

Web Components are custom elements with their custom tag name, layout and behavior.

For example, you could create an element that uses the tag `<address-field>` and includes street, town and zip code fields with their labels, along with the code to populate the town after the user enters the zip code.

### Summary of steps

Here is a summary of the steps to create a Web Component:

1) Create a new class that derives from `WebComponent`.
2) Add the `LaraWebComponent` attribute to the class. (The `LaraUI.PublishAssemblies` method registers decorated classes.)
3) Create a parameterless constructor that calls the base constructor with your custom tag (e.g. "address-field")
4) In the constructor, call `AttachShadow()` to create a 'shadow'. This 'shadow' is the actual element tree that will be shown in the browser instead of your custom tag. Add elements inside the `ShadowRoot` element.
5) Create properties for your element.
6) Optionally, override the methods `GetObservedAttributes` and `OnAttributeChanged` to observe whenever consumers of your element change its attributes.
7) Optionally, add within the shadow tree `Slot` elements. Slots are placeholders for the consumers to insert their own elements inside. Example: you create a control that represents a tab pages control, and each Tab has a slot to insert its contents.

### Sample code available

The following examples are provided:

- A simple [counter](https://github.com/integrativesoft/lara/blob/master/src/SampleProject/Components/CounterComponent.cs) component with a [page](https://github.com/integrativesoft/lara/blob/master/src/SampleProject/Components/CounterPage.cs) that shows it.
- A [checkbox](https://github.com/integrativesoft/lara/blob/master/src/SampleProject/Components/CheckboxComponent.cs) component and a [page](https://github.com/integrativesoft/lara/blob/master/src/SampleProject/Components/CheckboxPage.cs) that shows it.
- A [card](https://github.com/integrativesoft/lara/blob/master/src/SampleProject/Components/CardComponent.cs) component with slots and a [page](https://github.com/integrativesoft/lara/blob/master/src/SampleProject/Components/CardPage.cs) that shows it.
