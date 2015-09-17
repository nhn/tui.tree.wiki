### Load required files
```html
...
<script type="text/javascript" src="code-snippet.js"></script>
<script type="text/javascript" src="tree.js"></script>
...
```

### Create flicking component

You can create rolling component with next options.

| Name  | Feature   |
|-------|-----------|
| id | A id for tree root element |
| data | A data to be used on tree |
| options | The options |
| options.modelOption | A inner option for model |
| options.template | A markup set to make element |
| options.openSet | A class name and button label to open state |
| options.closeSet | A class name and button label to close state |
| options.selectClass | A class name to selected node |
| options.valueClass | A class name that for selected zone |
| options.inputClass | A class name for input element |
| options.subtreeClass |  A class name for sub tree |
| options.depthLabels | A default label  each depth's nodes |
| options.helperPos | A related position for helper object |


```html
<div class="treeWrap" style="position:relative; border:1px solid #eaeaea;">
    <ul id="treeRoot1" class="tree"></ul>
</div>
```

```javascript
var tree = new ne.component.Tree('treeRoot1', data, {
    modelOption: {defaultState: 'open'},
    template: {
        EDGE_NODE: '<li class="edge {{State}}">' +
                    '<button type="button">{{StateLabel}}</button>' +
                    '<span id="{{NodeID}}" class="depth{{Depth}} {{ValueClass}}">{{Title}}</span><em>{{DepthLabel}}</em>' +
                    '<ul class="{{Subtree}}" style="display:{{Display}}">{{Children}}</ul>' +
                '</li>',
        LEAP_NODE: '<li class="leap">' +
                    '<span id="{{NodeID}}" class="depth{{Depth}} {{ValueClass}}">{{Title}}</span><em>{{DepthLabel}}</em>' +
                '</li>'
    },
    openSet: ['open', '+'],
    closeSet : ['close', '-'],
    selectClass : 'selected',
    valueClass: 'values',
    inputClass: 'edit',
    subtreeClass: 'subtree',
    useDrag: true,
    useHelper: true,
    helperPos : {
        x: 10,
        y: -10
    },
    depthLabels: ['층', '열', '구역', '블록']
});
```

You can create tree instance with this code.

### Attach custom event

* 'select' custom event run your callback with selected node value

```javascript
t.model.on('select', function(object) {
    document.getElementById('selectValue').value = object.value;
});
```

* 'rename' custom event run your callback with renamed node

```javascript
t.model.on('rename', function(object) {
    document.getElementById('selectValue').value = object.value + '노드 이름 변경';
    return true;
});
```

### Notice
* The data have to be hierarchy data.

