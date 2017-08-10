***

NOTE: DOCS NEED UPDATING - BETTER TO USE WORKING SIMPLE DEMO CODE AS A REFERENCE INSTEAD! :)

[Demo SPA](https://kasargeant.github.io/unseen/demo/)

[Source](https://github.com/kasargeant/unseen/tree/master/src/js/demo)


***

## OLD DOCS
## Introduction

Unseen uses a typical Model-View-Controller architecture for it's composition.  The only addition to that trinity - is a simple JS object called the Schema - which contains the field/key names for the user-defined data together with whatever default values are required.

## The Schema

```javascript
const schema = {"id": 0, "idn": "unnamed", "class": "unknown", "type": "unknown", "name": "Unnamed"};
```

## The Model

From this, can be derived a validatable individual Model:-

```javascript
let myModel = new Unseen.Model({"id": 123, "idn": "015695954", "type": "test", "name": "Test Street"}, {
    schema: schema
});
```

## The ModelCollection

Or, a ModelCollection such as:-

```javascript
let myModelCollection = new Unseen.ModelCollection(rawData, {
    schema: schema
});
```

## The View

An individual Model instance can 'back' an individual View like:-

```javascript
class MyView extends Unseen.View {

    initialize() {
        this.baseModel = myModel;
        this.id = "my-item";
        this.tag = "div";
        this.classList = ["card"];
    }

    events() {
        return {
            "#button-delete": ["click", "deleteAction"]
        };
    }

    template(model, idx) {
        return `
            <div class="card-header">
                <h4 class="card-title">${model.id}</h4>
                <h6 class="card-subtitle">${model.name}</h6>
            </div>
            <div class="card-body">
                ${model.id}: ${model.type} - ${model.name}
            </div>
            <div class="card-footer">
                <button id="button-delete" class="btn btn-primary">Delete</button>
            </div>`;
    }

    deleteAction(evt) {
        console.log(`deleteAction for ${this._id} called by ${JSON.stringify(evt)}.`);
        this.destroy();
    }
}
let myViewInstance = new MyView(myModel);
```

## The ViewCollection

And a ModelCollection instance can 'back' a ViewCollection like:-

```javascript
class MyViewCollection extends Unseen.ViewCollection {
    initialize() {
        this.baseClass = MyView;
        this.id = "my-list";
        this.tag = "div";
        this.classList = ["container"];
    }
}
let myViewCollection = new MyViewCollection(myModelCollection);
```

## Getting the results...

Finally, rendering can server-side as well as in the browser.  And at present (THOUGH THIS WILL DEFINITELY BE RE-DESIGNED) that can be done by:-

```javascript
// RENDER: SERVER-SIDE
let markupResult = {html: ""};
// myView._renderMarkup(false, markupResult);
myViewCollection._renderMarkup(false, markupResult);
console.log(markupResult.html);
```

And in the browser, with just:-
```javascript
// RENDER: ONLINE
myView._renderMarkup(true);
myViewCollection._renderMarkup(true);
```

