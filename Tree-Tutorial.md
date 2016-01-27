# v1.1.0
### Load required files
```html
...
<script type="text/javascript" src="code-snippet.js"></script>
<script type="text/javascript" src="tree.js"></script>
...
```

### Parameters

| Name  | Feature   |
|-------|-----------|
| data | Tree node data |
| options | Tree options. Reference the [default options](#default-options). |
| options.rootElement | Tree root element |
| options.nodeIdPrefix | Default id-prefix of tree-node |
| options.nodeDefaultState | Default state of tree-node |
| options.template | Markup set to make tree-node element (internal, leaf) |
| options.stateLabels | Toggle button state label |
| options.classNames | Class names for tree |

### Default Options
```js

{
    rootElement: document.createElement('UL'),
    nodeIdPrefix: 'tui-tree-node-'
    nodeDefaultState: 'closed',
    stateLabels: {
        opened: '-',
        closed: '+'
    },
    classNames: {
        openedClass: 'tui-tree-opened',
        closedClass: 'tui-tree-closed',
        selectedClass: 'tui-tree-selected',
        subtreeClass: 'tui-tree-subtree',
        toggleBtnClass: 'tui-tree-toggleBtn',
        textClass: 'tui-tree-text',
        iuputClass: 'tui-tree-input'
    },
    template: {
        internalNode:
        '<li id="{{id}}" class="tui-tree-node {{stateClass}}" data-node-id="{{id}}">' +
            '<button type="button" class="{{toggleBtnClass}}">{{stateLabel}}</button>' +
            '<span class="{{textClass}}">{{text}}</span>' +
            '<ul class="{{subtreeClass}}">{{children}}</ul>' +
        '</li>',
        leafNode:
        '<li id="{{id}}" class="tui-tree-node tui-tree-leaf" data-node-id="{{id}}">' +
            '<span class="{{textClass}}">{{text}}</span>' +
        '</li>'
    }
}
```

### Example

```html
<div class="treeWrap" style="position:relative; border:1px solid #eaeaea;">
    <ul id="treeRoot1" class="tree"></ul>
</div>
```

```javascript
var data = [
    {text: 'rootA', children: [
        {text: 'root-1A'},
        {text: 'root-1B'},
        {text: 'root-1C'},
        {text: 'root-1D'},
        {text: 'root-2A', children: [
            {text:'sub_1A', children:[
                {text:'sub_sub_1A'}
            ]},
            {text:'sub_2A'}
        ]},
        {text: 'root-2B'},
        {text: 'root-2C'},
        {text: 'root-2D'},
        {text: 'root-3A', children: [
            {text:'sub3_a'},
            {text:'sub3_b'}
        ]},
        {text: 'root-3B'},
        {text: 'root-3C'},
        {text: 'root-3D'}
    ]},
    {text: 'rootB', children: [
        {text:'B_sub1'},
        {text:'B_sub2'},
        {text:'b'}
    ]}
];

var tree1 = new tui.component.Tree(data, {
    rootElement: document.getElementById('treeRoot'),
    nodeDefaultState: 'opened'
});
```

