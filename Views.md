Views are created by extending Unseen's base View class:-

```javascript
class ArticleView extends Unseen.View {

    initialize() {
        this.tag = "article";
    }

    template(model, idx) {
        return `<div id="somediv">${model.id}: ${model.type} - ${model.name}</div>
                <button id="button-delete" class="pure-button">Delete article</button>`;
    }

    events() {
        return {
            "#button-delete": ["click", "actionDelete"]
        };
    }

    actionDelete(evt) {
        console.log(`deleteAction for ${this._id} called by ${JSON.stringify(evt)}.`);
        this.destroy();
    }
}
```