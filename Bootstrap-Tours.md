GCV supports tours via [Bootstrap Tour](http://bootstraptour.com/). To add a tour to GCV, place the tour script in `config/tours` and add an entry for the tour in `config/config.json` (see [Client Configuration](https://github.com/legumeinfo/lis_context_viewer/wiki/Client-Configuration)). GCV defines a variety of functions in the global namespace (listed below) to help you make Bootstrap tours that function well in a single-page application. See the default tour - `config/tours/default.js` - for examples of how to use these functions.

## Helpful Functions

The following functions are defined by GCV and added to the global JavaScript namespace so that scripts outside of the GCV, in this case Bootstrap Tours, can easily interact with GCV.

### universalClick

A function that programmatically clicks on the specified element, including elements created by other scripts, such as D3. Optionally, the function will wait for the specified element to be added to the DOM before attempting to click on it.

* **Usage:**

  `universalClick(selector, options)`

* **Arguments:**

  `selector`- A CSS selector (String) used to select the element to be clicked.
  `options` - An optional object that specifies optional parameter values:
  * `callback` - A parameterless void function to call when the click event.
  * `timeout` - The number of milliseconds (int) to wait for the element defined by `selector` to be added to the DOM before aborting (default=0).
  * `error` - A parameterless void function to call if more than `timeout` milliseconds are spent waiting for the element defined by `selector` to be added to the DOM.

* **Value:**

  None

* **Examples:**

```javascript
universalClick("#foo");
var options = {
  callback: () => console.log("Success!"),
  timeout: 100,
  error: () => console.log("Failure!"),
};
universalClick("#bar", options);
```