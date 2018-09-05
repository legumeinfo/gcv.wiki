GCV supports tours via [Bootstrap Tour](http://bootstraptour.com/). To add a tour to GCV, place the tour script in `config/tours/` and add an entry for the tour in `config/config.json` (see [Client Configuration](https://github.com/legumeinfo/lis_context_viewer/wiki/Client-Configuration)). GCV defines a variety of functions in the global namespace (listed below) to help you make Bootstrap tours that function well in a single-page application. See the default tour - `config/tours/default.js` - for examples of how to use these functions.

## Helpful Functions

The following functions are defined by GCV and added to the global JavaScript namespace so that scripts outside of the GCV, in this case Bootstrap Tours, can easily interact with GCV.

### documentReadyPromise

A function that returns a promise that resolves when the document is ready.

* **Usage:**

  `documentReadyPromise()`

* **Arguments:**

  None

* **Value:**

  A promise that resolves when the document is ready.

* **Examples:**

```javascript
documentReadyPromise()
  .then(() => console.log("Success!"))
  .catch(() => console.log("Failure!"))
  .finally(() => console.log("Indifferent!"));
```

### isVisible

A function that returns a boolean indicating whether or not the specified element is visible.

* **Usage:**

  `isVisible(selector)`

* **Arguments:**

  `selector` - A CSS selector (String) used to select the element to check the visibility of.

* **Value:**

  A boolean indicating whether or not the element defined by `selector` is visible.

* **Examples:**

```javascript
if (isVisible("#foo")) {
  console.log("Visible!");
}
```

### scrollToSelector

A function that programmatically scrolls the specified container to the specified child element.

* **Usage:**

  `scrollToSelector(container, selector, options)`

* **Arguments:**

  `container` - A CSS selector (String) used to select the container to be scrolled.<br>
  `selector` - A CSS selector (String) used to select the child element of `container` to scroll to.<br>
  `options` - An optional object that specifies optional parameter values:
  * `callback` - A parameterless void function that is called after the scroll has completed.
  * `duration` - The number of milliseconds (int) that the scroll should take (default=500).

* **Value:**

  None

* **Examples:**

```javascript
scrollToSelector("#foo", "#bar");
var options = {
  callback: () => console.log("Success!"),
  duration: 100,
};
waitForElement("#foo", "#bar", options);
```

### universalClick

A function that programmatically clicks the specified element, including elements created by other scripts, such as D3. Optionally, the function will wait for the specified element to be added to the DOM before attempting to click it.

* **Usage:**

  `universalClick(selector, options)`

* **Arguments:**

  `selector` - A CSS selector (String) used to select the element to be clicked.<br>
  `options` - An optional object that specifies optional parameter values:
  * `callback` - A parameterless void function to call after the click event.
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

### waitForElement

A function that waits for the specified element to be added to the DOM. Optionally, the function will call a specified callback function after the specified element has been added to the DOM.

* **Usage:**

  `waitForElement(selector, options)`

* **Arguments:**

  `selector` - A CSS selector (String) used to select the element to be waited for.<br>
  `options` - An optional object that specifies optional parameter values:
  * `callback` - A void function that is called after the element defined by `selector` has been added to the DOM. The HTMLElement defined by `selector` will be passed as a argument.
  * `timeout` - The number of milliseconds (int) to wait for the element defined by `selector` to be added to the DOM before aborting (default=Infinity).
  * `error` - A parameterless void function to call if more than `timeout` milliseconds are spent waiting for the element defined by `selector` to be added to the DOM.

* **Value:**

  None

* **Examples:**

```javascript
waitForElement("#foo");
var options = {
  callback: (element) => console.log(element),
  timeout: 100,
  error: () => console.log("Failure!"),
};
waitForElement("#bar", options);
```

### window.gcvGo

A function that exposes the Angular router to allow external scripts to update the GCV URL without causing the page to reload - single-page navigation. Note, any query string parameters will be added to the query string parameters already in the URL.

* **Usage:**

  `window.gcvGo(url)`

* **Arguments:**

  `url` - A URL (String) to navigate to.

* **Value:**

  None

* **Examples:**

```javascript
window.gcvGo("/search/lfo/arath.Col.AT5G07830?match=10&mismatch=-1&gap=-1&score=30&threshold=25");
window.gcvGo("/multi/lotja.Lj0g3v0166889,cicar.Ca_05015_gene,glyma.Glyma.06G088000");
```