# v1.1.0

You can apply these features. 

1. Selection (name: "Selectable")
2. inline-Editing (name: "Editable")
3. Drag&Drop (name: "Draggable")

#### Basic
```js
tree.enableFeature(name, options);
tree.disableFeature(name);
```

#### Selection
* No options
* It fires "select" event with nodeId
```js
tree.enableFeature('Selectable');
tree.on('select', function(nodeId) {
    console.log(nodeId);
});
```

#### Inline-editing
* Options `(Name: Type - Description)`
  * eiditableClassName: `string` Class name of editable elements in tree
  * dataKey: `string` Key name of node data to set value
  * inputClassName: `string` Class name of input element

```js
tree.enableFeature('Editable', {
    enableClassName: tree.classNames.textClass,
    dataKey: 'text',
    inputClassName: 'myInputClass'
});
```
#### Drag&Drop
* Options
  * useHelper: `boolean` Flag for Using helper (guide element)
  * helperPos: `{x: number, y: number}` Helper position based on mouse pointer
  * rejectedTagNames: `Array.<string>` No draggable tag names
  * rejectedClassNames: `Array.<string>` No draggable class names

```js
tree.enableFeature('Draggable', {
    useHelper: true,
    helperPos: {x: 5, y: 2},
    rejectedTagNames: ['UL', 'INPUT', 'BUTTON'],
    rejectedClassNames: ['elementHavingSomeClassIsNotDraggable', 'myClass']
});
```

#### All features example
```js
tree
 .enableFeature('Selectable')
 .enableFeature('Editable', {
     enableClassName: tree.classNames.textClass,
     dateKey: 'text',
     inputClassName: 'myInput'
 })
 .enableFeature('Draggable', {
     useHelper: true,
     helperPos: {x: 5, y: 2},
     rejectedTagNames: ['UL', 'INPUT', 'BUTTON'],
     rejectedClassNames: ['elementHavingSomeClassIsNotDraggable', 'myClass']
 });
```