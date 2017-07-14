Boilerplate for creating your own View collections is as follows:-

```javascript
class MyViewCollection extends ViewCollection {
    constructor(modelCollection, parent, id) {
        super(MyView, modelCollection, parent, id);
    }
}
```