GCV supports tours via [Bootstrap Tour](http://bootstraptour.com/). To add a tour to GCV, place the tour script in `config/tours/` and add an entry for the tour in `config/config.json` (see [Client Configuration](https://github.com/legumeinfo/lis_context_viewer/wiki/Client-Configuration)). GCV defines a variety of functions in the global namespace (see Helpful Functions) to help you make Bootstrap tours that function well in a single-page application. See the default tour - `config/tours/default.js` - for examples of how to use these functions.

## Anatomy of a Tour

Bootstrap Tours are highly configurable (see [Bootstrap Tour API](http://bootstraptour.com/api/)). Here we will discuss configurations that allow Bootstrap Tours to play nice with GCV, and more generally single-page applications.

### Step paths and the redirect function

There are two techniques commonly used to ensure the URL is correct for a particular step in a tour:

1. Manually check and set the URL in the step's `onNext` function.
2. Set the step's `path` attribute to the desired URL.

Though both techniques have their merits, we endorse the latter because it preserves the functionality of the "prev" button and ensures that the URL is correct when resuming the tour at an arbitrary step. Unfortunately, there are a few nuances to get the `path` method to play nice with GCV.

When a step's `path` attribute is set to a specific URL string, Bootstrap Tour will redirect to this URL using `document.location.href`. This will reload the entire page, rather than changing the URL and letting the application react in a single-page manner. Once the URL has changed, the step will only be shown if the URL exactly matches the value of the step's `path` attribute. This is a problem because GCV encodes its state as URL query string parameters, meaning any query string parameters missing from a GCV URL will be automatically added, thus preventing the step from being shown. So if you're OK with the application reloading every time the URL changes and explicitly specifying every query string parameter in each step's `path` attribute, then you can use this method verbatim. But we recommend the following:

A step's `path` attribute may also be set to a [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp). In this case, Bootstrap Tour checks that the URL matches the RegExp, meaning you can provide a regular expression that matches, for example, a specific gene search and any arbitrary query string parameters in addition to specific query string parameters you want the URL to include (see `config/tours/default.js` for an example). If the URL does not match the RegExp, the Bootstrap Tour will call the tour's redirect function. Since the default function sets `document.location.href` to the value of the step's `path` attribute, which in this case is a RegExp, a custom redirect function must be specified. Only the current step's `path` attribute value is passed to the redirect function, but the current step number and the step itself can be retrieved within the scope of the function, meaning any attribute of the current step or an auxiliary data-structure may be used when performing the redirect. Furthermore, defining your own redirect function allows you to use a single-page friendly method of changing the URL, such as `window.gcvGo` described in Helpful Functions. Below is an example of how a tour might be configured for GCV:

```javascript
var tour = new Tour({
  ...
  redirect: function (path) {
    if (path instanceof RegExp) {
      var i = this.getCurrentStep();
      var step = this.getStep(i);
      window.gcvGo(step.pathString);
    } else {
      window.gcvGo(path);
    }
  },
  ...
  steps: [
    ...
    {
      ...
      path: new RegExp(/* matches specific search/multi path + specific/arbitrary query string parameters */),
      pathString: "/search/lfo/arath.Col.AT5G07830?match=10&mismatch=-1&gap=-1&score=30&threshold=25",
      ...
    }
    ...
  ],
});
```

### The step onShow function and promises

In addition to being associated with specific URLs, steps may also be associated with specific elements in the page, some of which may be added dynamically in response to certain UI events. In this case, it is important to ensure that the elements a step is associated with are present in the page before attempting to show the step. This can be achieved using a step's `onShow` function, which is called just before the step is shown. A useful property of this function is that if it returns a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise), the step will not be shown until the promise is resolved. So, for example, if you wanted a tour that has all its steps wait for the document to be ready by default and a step that needs to click on an element to show its associated element, you would define it as follows (see Helpful Functions for an explanation of the various functions):

```javascript
var tour = new Tour({
  ...
  onShow: function (tour) {
    return documentReadyPromise();
  },
  ...
  steps: [
    ...
    {
      ...
      element: "#bar",
      onShow: function (tour) {
        return documentReadyPromise()
          .then(() => new Promise((resolve) => {
            if (!isVisible("#bar")) {
              universalClick("#foo", {callback: resolve});
            } else {
              resolve();
            }
          }));
      },
      ...
    }
    ...
  ],
});
```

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