To configure the Genome Context Viewer client, edit the `config.json` file in the `client/src/config/` directory.
When the app is built, the compiled code is saved to `client/dist/`.
This includes a copy of the `config` directory and its contents.
Edit `config.json` in this copy to configure the built version of the client.
The json contains a list of data-store objects and conforms to the following schema:

```javascript
{
  "brand": {
    "favicon": String  // URL to favicon
    "url": String,
    "img": String,  // URL to brand image
    "name": String,
    "slogan": String,
    "hide": Boolean  // whether or not to hide the name and slogan until a mouseover (default=true)
  },
  "communication": {
    "communicate": boolean,  // whether communication should be enabled (false by default
    "channel": String  // the default channel (communication will not be available if not defined)
  },
  "dashboard": {
    "search": {
      "img": String  // URL to example screenshot
      "caption": String
    },
    "multi": {
      "img": String  // URL to example screenshot
      "caption": String
    },
    "examples": [String, ...]  // each string should contain HTML with a description and link to an example
  },
  "tours": [
    {
      "script": String  // a script in config/tours/
      "name": String  // the tour variable declared in the script
    },
    ...
  ],
  "miscellaneous": {
    "geneSearchPlaceholder": String,
  },
  "servers": [ 
  {
    "id": String,  // a unique identifier with no spaces or symbols
    "name": String,  // the name displayed in the UI
    "description": String  // A brief description of the server
    "website": String  // URL to server's website
    "microMulti": {
      "type": "GET" | "POST",
      "url": String
    },  
    "microSearch": {
      "type": "GET" | "POST",
      "url": String
    },  
    "microQuery": {
      "type": "GET" | "POST",
      "url": String
    },  
    "macro": {
      "type": "GET" | "POST",
      "url": String
    },
    "macroColors": {
      "scriptUrl": String,  // the JavaScript script that will provide the coloring function for macro-synteny data loaded from this data-store
      "functionName": String,  // the coloring function exported by the script
    },
    "familyTreeLink": {
      "type": "GET" | "POST",
      "url": String
    },
    "geneLinks": {
      "type": "GET" | "POST",
      "url": String
    },  
    "plotGlobal": {
      "type": "GET" | "POST",
      "url": String
    },  
    "nearestGene": {
      "type": "GET" | "POST",
      "url": String
    }   
  },
  ...
]}
```