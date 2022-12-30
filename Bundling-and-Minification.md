Bundling and minification techniques were introduced in MVC 4 to improve request load time. Bundling allows us to load the bunch of static files from the server in a single HTTP request.
The following figure illustrates the bundling technique:
![](https://www.tutorialsteacher.com/Content/images/mvc/bundling-1.png)

In the above figure, the browser sends two separate requests to load two different JavaScript file MyJavaScriptFile-1.js and MyJavaScriptFile-2.js.

The bundling technique in ASP.NET MVC allows us to load more than one JavaScript file, MyJavaScriptFile-1.js and MyJavaScriptFile-2.js in one request, as shown below

![](https://www.tutorialsteacher.com/Content/images/mvc/bundling-2.png)

## Minification
Minification technique optimizes script or CSS file size by removing unnecessary white space and comments and shortening variable names to one character.

For example, consider the following JavaScript function.

`sayHello = function(name){`
    `//this is comment`
    `var msg = "Hello" + name;`
    `alert(msg);`
`}`

Minification will remove the unnecessary white spaces, comments, and shortening variable names to reduce the characters, which will reduce the size of the JavaScript file. The above JavaScript will be minimized as the following script.

`sayHello=function(n){var t="Hello"+n;alert(t)}`