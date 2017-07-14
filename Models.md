Models are created with an initial object literal - to provide both the keys of the data model - as well as default values to apply - when appropriate.

```javascript
class RoadModel extends Model {
    constructor(record, parent) {
        let definition = {"id": 0, "idn": "unnamed", "class": "unknown", "type": "unknown", "name": "Unnamed"};
        super(definition, record, parent);
    }
}
```