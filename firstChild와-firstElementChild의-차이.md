# firstChild와 firstElementChild의 차이
`firstChild`와 `firstElementChild`는 DOM 요소의 자식 요소에 대한 접근 방법입니다. 그러나 두 가지 중요한 차이점이 있습니다:

1. **`firstChild`**:
   - `firstChild`는 해당 요소의 첫 번째 자식 노드를 반환합니다. 이 노드는 텍스트 노드, 주석 노드 또는 엘리먼트 노드가 될 수 있습니다.
   - 만약 첫 번째 자식이 텍스트 노드나 주석 노드일 경우, 이 노드를 반환합니다.
   - 예를 들어, `<div>` 요소 내부에 `<p>`와 텍스트 노드가 있다면 `divElement.firstChild`는 텍스트 노드를 반환합니다.

2. **`firstElementChild`**:
   - `firstElementChild`는 해당 요소의 첫 번째 자식 엘리먼트 노드를 반환합니다. 즉, 텍스트 노드나 주석 노드는 무시하고 엘리먼트만을 고려합니다.
   - 만약 첫 번째 자식이 엘리먼트가 아니라면 `null`을 반환합니다.
   - 예를 들어, `<div>` 요소 내부에 `<p>`와 텍스트 노드가 있다면 `divElement.firstElementChild`는 `<p>` 엘리먼트를 반환합니다.

예시:

```html
<div id="parent">
  <p>첫 번째 자식 엘리먼트</p>
  텍스트 노드
</div>
```

```javascript
const parentElement = document.getElementById('parent');

console.log(parentElement.firstChild);         // 출력: #text (텍스트 노드)
console.log(parentElement.firstElementChild);  // 출력: <p> (첫 번째 자식 엘리먼트)
```

요약하면, `firstChild`는 모든 종류의 노드를 고려하고, `firstElementChild`는 엘리먼트 노드만을 고려합니다.

이번 프로젝트에서는 엘리먼트를 가져오기 위해서 주로 firstElementChild를 사용했습니다.

## 참고
- firstElementChild: https://developer.mozilla.org/en-US/docs/Web/API/Element/firstElementChild
- firstChild: https://developer.mozilla.org/en-US/docs/Web/API/Node/firstChild