### Feature description
- When getting data or occuring user action on tree component, this feature is request and response to server using Ajax.
- Dependency : `jQuery`
- Apply to `tui-tree-component` __v1.5.0__ 

### Feature operation description
- When occurring read action on tree component, server is requested by options. And server respond with success data then tree view is updated.
- If server respond with failed data or is on error, tree view is not updated and each custom event can handle current state.
- View on [example page](https://nhnent.github.io/tui.component.tree/latest/tutorial-ajaxFeature.html)

### How to use

#### Step 1. Include dependency file `jQuery` (later v1.8.3)
```html
...
<script type="text/javascript" src="jquery.js"></script>
...
```

#### Step 2. Enable feature with options (_Options description see below_)
```js
var options = {
    command: {
        read: {
            url: 'api/read',
            type: 'get',
            dataType: 'json'
            data: {
               paramA: 'a',
               paramB: 'b'
            }
        },
        create: {
            url: 'api/create',
            type: 'post',
            data: function(params) {
                return {
                    pid: params.parentId
                };
            }
        },
        remove: {
            url: function(params) {
                return 'api/remove/' + params.nodeId;
            }
        }
        ...
    },
    parseData: function(command, response) {
        if (command === 'read') {
            return response.code === '200' ? response.tree : false;
        } else {
            return response.code === '200';
        }
    }
};

tree.enableFeature('Ajax', options);
```

**Each options description**

| 1 depth | 2 depth | Type | Description |
|---------|---------|------|-------------|
| command | | `{object}` | Server request data options of each action |
| | read | `{object}` | Server request date of __read tree nodes__ action |
| | create | `{?object}` | Server request data of __create node__ action |
| | update | `{?object}` | Server request data of __update node__ action |
| | remove | `{?object}` | Server request data of __remove node__ action |
| | removeAllChildren | `{?object}` | Server request data of __remove all children nodes__ action |
| | move | `{?object}` | Server request data of __move node__ action |
| parseData | | `{?function}` | Callback method that remake server response data |
| loaderClassName | | `{?string}` | Class name of loader image (default `tui-tree-loader`) |
| isLoadRoot | | `{?boolean}` | Whether re-rendering nodes from root after Ajax feature is enabled or not |

**`options.command[COMMAND_NAME]` : Options info of each action**

| Option Name | Type | Description |
|---------|---------|---------|------|-------------|
| url | `{string|function}` | - API URL<br>- When setting Restful API, using callback that returns URL |
| type | `{?string}` | - Server request method type : `get` or `post`<br>- default `get` |
| dataType | `{?string}` | - Server response data type : `json` or `jsonp`<br>- default `json` |
| jsonpCallback | `{?string}` | - Name of executing callback function in terms of server response data type is `jsonp`<br>- When this option is used, need to set `type: get`, `dataType: jsonp` options |
| data | `{?object|?function}` | - Server request parameters value<br>- When you try to remake parameters, using callback that return remaking parameters |

**`options.parseData` : Parameters info of callback method**

| Parameter Name | Description |
|---------|-----|
| command | Each command value to `options.command` option |
| response | Server response data |

#### Step 3. Register custom events
 - There is no need to register all custom events. (Optional)
 - When firing custom events, each event callback can use parameters.

```js
tree.on({
    beforeAjaxRequest: function(command, data) {
        // Control server request
        ...
    },
    successAjaxResponse: function(command, data) {
        // Control server success response
        ...
    },
    failAjaxResponse: function(command) {
        // Control server fail response (Server respond data, but response data is invalid)
        ...
    },
    errorAjaxResponse: function(command) {
        // Control server error response
        ...
    }
});
```

### List of Tree API that using Ajax after feature is enabled
| API | Command Name | Parameters of `url` & `data` callback method |
|---|---|---|
| open | read | params.nodeId |
| toggle | read | params.nodeId |
| resetData | read | params.nodeId |
| add | create | params.parentId<br>params.data |
| setNodeData | update | params.nodeId<br>params.data<br>params.type |
| removeNodeData | update | params.nodeId<br>params.data<br>params.type |
| remove | remove | params.nodeId |
| removeAllChildren | removeAllChildren | params.parentId |
| move | move | params.nodeId<br>params.newParentId<br>params.index |

### Reference
- API : https://nhnent.github.io/tui.component.tree/latest
- Sample page : https://nhnent.github.io/tui.component.tree/latest/tutorial.html