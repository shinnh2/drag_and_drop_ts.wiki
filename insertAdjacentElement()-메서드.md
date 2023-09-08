# insertAdjacentElement() 메서드
이 메서드는 인자로 받은 노드를 해당 요소의 지정된 위치의 DOM 트리에 삽입합니다.

```tsx
this.hostElement.insertAdjacentHTML('afterbegin', this.element);
```

- 첫번째 인자: 메서드를 사용하려는 대상과의 상대적인 위치를 나타내는 문자열입니다. 다음 속성 중 하나를 사용합니다.
  - `beforebegin` : 엘리먼트 이전에 위치합니다. 오직 엘리먼트가 DOM 트리에 있고 부모 요소를 가지고 있을 때만 유효합니다.
  - `afterbegin` : 엘리먼트의 자식 중 첫번째로 위치합니다.
  - `beforeend` : 엘리먼트의 자식 중 마지막으로 위치합니다.
  - `afterend` : 엘리먼트 이후에 위치합니다. 오직 엘리먼트가 DOM 트리에 있고 부모 요소를 가지고 있을 때만 유효합니다.
- 두번째 인자: 트리에 삽입될 엘리먼트입니다.

이번 프로젝트에서는 템플릿 내부의 태그를 불러오는데 사용했으며,
예시의 form태그는 첫번째 자식요소로 사용해야 하므로 afterbegin속성을 사용했습니다.

insertAdjacentHTML()메서드와 헷갈리지 말아야 합니다. 
insertAdjacentHTML는 문자열을 인자로 받지만 insertAdjacentElement는 엘리먼트를 인자로 받습니다.
헷갈려서 사용하면 타입 에러가 나므로 주의해야 합니다.

## 참고
- https://developer.mozilla.org/ko/docs/Web/API/Element/insertAdjacentHTML