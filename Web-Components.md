#Custom Elements


## What is Web Component?

###Web Component
- consist of four major technologies 
    - **Custom Elements**: describes the method for enabling the author to define and use new types of DOM elements in a document
    - **HTML Templates**: a method for declaring inert DOM subtrees
    - **Shadow DOM**: describe a method for establishing and mantaining functional boundaries between DOM trees and how these trees interact with each other within a document, thus enabling better functional encapsulation within the DOM
    - **HTML Imports**: include and reuse HTML documents in other HTML documents
- native implementation for creating reusable user interface
- is NOT Google Polymer

With customElements, it is possible to create your own custom tags. E.g `<my-tag></my-tag>`.


```javascript

class TagComponent extends HTMLElement {
  constructor() {
    super()
  }
  
  createdCallback() {
    // an instance of the element is created
  }
  
  attachedCallback() {
    // an instance was inserted into the document
  }
  
  detachedCallback() {
    // 	an instance was removed from the document
  }
  
  attributeChangedCallback(attrName, oldVal, newVal) {
    // an attribute was added, removed, or updated
  }
}

const Tag = document.registerElement('my-tag', TagComponent);

//CSS4 Grid Layout
```

### DRAFTS
- how to structure a web component application
- best practices from designing a huge component
- too many HTML imports issues