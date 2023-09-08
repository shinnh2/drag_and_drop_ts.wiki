# Document.importNode()
현재 문서가 아닌 외부 문서의 노드를 복사하여 현재 문서에 넣을 수 있도록 해줍니다.

ProjectInput 클래스
```tsx
const importedNode=document.importNode(this.templateElement.content, true);
```

- 첫번째 인자: 다른 문서에서 가져올 노드입니다. 
해당 프로젝트에서는 템플릿 엘리먼트에서 내용을 가져오기 위해 사용했습니다.
content속성이 붙는 이유는 템플릿 엘리먼트 자체가 아니라 그 안의 내용만 필요하기 때문입니다.
- 두번째 인자: 불리언 타입으로 노드의 자식 요소들을 포함하여 가져올 것인지에 대한 여부를 결정합니다.
즉 깊은 복사 여부를 결정합니다.

- 참고: https://developer.mozilla.org/ko/docs/Web/API/Document/importNode

