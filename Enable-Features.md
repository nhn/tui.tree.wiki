# v1.5.0

You can apply these features. 

1. Selection (name: "Selectable")
2. inline-Editing (name: "Editable")
3. Drag & Drop (name: "Draggable")
4. Context Menu (name: "ContextMenu")
5. Ajax (name: "Ajax")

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
* Options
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
#### Drag & Drop (extend)
* Options
  * useHelper: `boolean` Flag for Using helper (guide element)
  * helperPos: `{x: number, y: number}` Helper position based on mouse pointer
  * rejectedTagNames: `Array.<string>` No draggable tag names
  * rejectedClassNames: `Array.<string>` No draggable class names
  * autoOpenDelay: `number` Delay time while dragging to be opened
  * isSortable: `boolean` Flag of whether using sortable dragging
  * hoverClassName: `string` Class name for hovered node
  * lineClassName: `string` Class name for moving position line
  * lineBoundary: `{top: number, bottom: number}` Boundary value for visible moving line

```js
tree.enableFeature('Draggable', {
    useHelper: true,
    helperPos: {x: 5, y: 2},
    rejectedTagNames: ['UL', 'INPUT', 'BUTTON'],
    rejectedClassNames: ['elementHavingSomeClassIsNotDraggable', 'myClass'],
    autoOpenDelay: 1500,
    isSortable: true,
    hoverClassName: 'tui-tree-hover'
    lineClassName: 'tui-tree-line',
    lineBoundary: {
        top: 10,
        bottom: 10
    }
});

tree.on('move', function(e) {
    console.log(e.nodeId);
    console.log(e.originalParentId);
    console.log(e.newParentId);
    console.log(index);
});
```

#### Context Menu
* Options
  * menuData : `Array.<object>` Context menu data
  * menuData[i].title : `string` Name of each context menu
  * menuData[i].command : `string` Key of each context menu (optional) If it has value, setting `cmd` value in custom event   
  * menuData[i].seperator : `boolean` Flag of using seperator (optional)
  * menuData[i].menu : `<Array.<object>` Children of each context menu (optional)

```js
tree.enableFeature('ContextMenu', { // create feature
    menuData: [
        {title: 'menu1', command: 'copy'},
        {title: 'menu2', command: 'paste'},
        {separator: true},
        {
            title: 'menu3',
            menu: [
                {title: 'submenu1'},
                {title: 'submenu2'}
            ]
        }
    ]
});

tree.on('selectContextMenu', function(e) { // custom event binding
    console.log(e.cmd); // menuData[i].title or menuData[i].command
    console.log(e.nodeId); // current selected node item id on context menu
});
```

#### Ajax
- [Korean Ver. Tutorial](https://github.com/nhnent/tui.component.tree/wiki/Ajax-%ED%94%BC%EC%B2%98-%EC%82%AC%EC%9A%A9-%EB%B0%A9%EB%B2%95-(Korean))
- [English Ver. Tutorial](https://github.com/nhnent/tui.component.tree/wiki/How-to-use-Ajax-feature-(English))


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