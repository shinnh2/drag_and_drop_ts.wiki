# `<template>`: 콘텐츠 템플릿 요소
템플릿 태그는 요소로 직접적으로 사용하는 것이 아니라 자바스크립트 등을 통해 엘리먼트를 동적으로 추가하고 싶을 때 주로 사용합니다.
보통 template태그 자체가 아닌 그 안의 내용만을 사용하며 이 경우 `content`속성을 사용합니다.

```html
    <template id="project-input">
      <form>
        <div class="form-control">
          <label for="title">Title</label>
          <input type="text" id="title" />
        </div>
        <div class="form-control">
          <label for="description">Description</label>
          <textarea id="description" rows="3"></textarea>
        </div>
        <div class="form-control">
          <label for="people">People</label>
          <input type="number" id="people" step="1" min="0" max="10" />
        </div>
        <button type="submit">ADD PROJECT</button>
      </form>
    </template>
```

이번 프로젝트에서는 사용자 입력을 받는 form 태그나 등록된 프로젝트 목록들이 나타나는 프로젝트 리스트 부분을 표현하기 위해 템플릿 태그를 사용하였습니다.

- 참고: https://developer.mozilla.org/ko/docs/Web/HTML/Element/template 