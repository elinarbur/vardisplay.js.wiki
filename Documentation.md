# Documentation
This is the vardisplay.js documentation. Page of contents:
* [Feature documentation / API](#feature-documentation--api)

## Feature documentation / API
Here you can find a list of methods (functions) you can call in your own JavaScript code to customize how the plugin works. Each function is a key in a JavaScript object. This object is called `vardisplay`. So if you wanted to call the function `run();` you would have to run `vardisplay.run();` for it to work.

### vardisplay.run()
Passes in no arguments, used to render all variables of the HTML page. Useful for re-rendering everything.

### vardisplay.render(name)
Passes in the name of the variable you want to render on the HTML page. Be sure the variable already exists in the HTML as `{{variableName}}`. Useful for rendering variables that haven't been defined when the page is first rendered. The function returns `true` if it succeeds and `false` if it does not succeed.

_Notice: the variable must be in the global scope for this function to work. If it is not globally available use the [renderAs()](#vardisplayrenderasname-value) function to render the locally available value as another variable._

### vardisplay.renderAs(name, value)
Passes in a value of any kind to be rendered in HTML as the string passed in as `name`. Useful for rendering values instead of variables or to render variables not in the global scope. The function returns `true` if it succeeds and `false` if it does not succeed.