A ModelCollection... is a collection of Models! ;)

You can create one from a Model, like so:-

```javascript
class RoadModelCollection extends ModelCollection {
    constructor(data) {
        super(RoadModel, data);
    }
}
```