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
* options
  * eiditableClassName: string - Class name of editable elements in tree
  * dataKey: string - Key of node data to set value
  * inputClassName: string - Classname of input element

#### Drag&Drop

#### Example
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