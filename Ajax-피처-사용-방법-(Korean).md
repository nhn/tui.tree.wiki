### 피처 설명
- 트리 컴포넌트에서 데이터를 가져오거나 액션이 발생할 때 Ajax 방식으로 서버와 통신할 수 있는 기능이다.
- `jQuery` 디펜던시를 가진다.
- `tui-component-tree` __v1.5.0__ 적용

### 피처 동작 설명
- 노드 데이터 읽기 액션이 발생했을 때 피처 활성화 옵션을 바탕으로 서버 요청을 하고 정상적으로 응답이 들어왔을 때 트리 뷰를 갱신하는 방식으로 처리된다.
- 서버 응답에 실패한 경우 트리 뷰는 갱신되지 않으며 각각의 커스텀 이벤트에서 상태를 처리할 수 있다.
- [샘플 페이지](https://nhnent.github.io/tui.component.tree/latest/tutorial-ajaxFeature.html)에서 기능 동작 확인이 가능하다.

### 사용 방법
#### Step 1. jQuery 추가 (v1.8.3 이상)
```html
...
<script type="text/javascript" src="jquery.js"></script>
...
```

#### Step 2. 옵션 설정하여 피처 활성화 (_옵션 설명은 하단 참조_)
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

**옵션 설명**

| 1 뎁스 | 2 뎁스 | 타입 | 설명 |
|---------|---------|------|-------------|
| command | | `{object}` | 각 액션에 해당하는 서버 요청 데이터 설정 값 |
| | read | `{object}` | __트리 노드 읽기__ 액션 서버 요청 데이터 |
| | create | `{?object}` | __트리 노드 생성__ 액션 서버 요청 데이터 |
| | update | `{?object}` | __트리 노드 수정__ 액션 서버 요청 데이터 |
| | remove | `{?object}` | __트리 노드 1개 삭제__ 액션 서버 요청 데이터 |
| | removeAllChildren | `{?object}` | __트리 하위 노드 전체 삭제__ 액션 서버 요청 데이터 |
| | move | `{?object}` | __트리 이동__ 액션 서버 요청 데이터 |
| parseData | | `{?function}` | 서버 응답 데이터를 가공할 수 있는 콜백 메서드 |
| loaderClassName | | `{?string}` | 로더 이미지 설정 클래스명 (기본 값 `tui-tree-loader`) |
| isLoadRoot | | `{?boolean}` | 중간에 피처 활성화 시 Ajax 호출하여 루트 노드부터 다시 렌더링할 것인지 여부 설정 |

**`options.command[COMMAND_NAME]` : 각 액션에 설정하는 옵션 값 정보**

| 옵션명 | 타입 | 설명 |
|---------|---------|---------|------|-------------|
| url | `{string|function}` | - API URL 설정<br>- 레스트풀(Restful) API 설정 시 콜백 함수로 URL 리턴 |
| type | `{?string}` | - 서버 요청 타입 : `get` or `post`<br>- 설정하지 않을 경우 기본 값 `get` |
| dataType | `{?string}` | - 서버 응답 데이터 타입 : `json` or `jsonp`<br>- 설정하지 않을 경우 기본 값 `json` |
| jsonpCallback | `{?string}` | - 서버 응답 데이터 타입이 `jsonp`인 경우 실행될 콜백 함수명<br>- 해당 옵션 사용 시 `type: get`, `dataType: jsonp` 설정 필요 |
| data | `{?object|?function}` | - 서버 요청 파라미터 값<br>- 파라미터를 가공할 경우 콜백 메서드에서 처리하여 객체를 리턴 |

**`options.parseData` : 콜백 메서드 파라미터 정보**

| 파라미터명 | 설명 |
|---------|-----|
| command | `options.command`에서 설정한 각 커맨드명 |
| response | 서버 응답 데이터 |

#### Step 3. 커스텀 이벤트 등록
 - 모든 커스텀 이벤트를 등록할 필요는 없다. (선택적)
 - 커스텀 이벤트 발생 시 각각 파라미터 값을 받을 수 있다.

```js
tree.on({
    beforeAjaxRequest: function(command, data) {
        // 서버 요청 전 처리
        ...
    },
    successAjaxResponse: function(command, data) {
        // 서버 응답 성공 처리
        ...
    },
    failAjaxResponse: function(command) {
        // 서버 응답 실패 처리 (응답 데이터를 받았으나 유효한 데이터가 아닌 경우 해당)
        ...
    },
    errorAjaxResponse: function(command) {
        // 서버 응답 에러 발생 처리
        ...
    }
});
```

### 피처 활성화 시 Ajax 동작하는 Tree API 목록
| API | 커맨드명 | `url` & `data` 콜백 메서드 파라미터 값 |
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

### 참고
- API : https://nhnent.github.io/tui.component.tree/latest
- 샘플 페이지 : http://nhnent.github.io/tui.component.tree/latest/tutorial-ajax_.html