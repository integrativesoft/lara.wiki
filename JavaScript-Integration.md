The main reason to want to execute JavaScript is to include 3rd party tools and libraries already available. This can range from simple things like a 'photo gallery' to more advanced apps like 'Google Maps'.

There are different ways to include and execute JavaScript from Lara.

- Include in your document a <script> tag that references a JavaScript file
- Include your JavaScript code directly into your document JavaScript code
- Call `context.JSBridge.Submit(javaScriptCode)` from your C# code

To use Lara to host your own JavaScript files, check out [[Publishing files]].

The `JSBridge.Submit` method receives a string with code and passes it to the client to execute:
- The client executes the code after the server has finished processing the event that yielded the `Submit` call.
- If there is more than one JSBridge.Submit call, they will be executed in the order that they were created.

For more information about inserting JavaScript into HTML documents, check this [page](https://stackoverflow.com/questions/13739568/how-do-i-link-a-javascript-file-to-a-html-file).