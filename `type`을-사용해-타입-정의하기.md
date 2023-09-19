# `type`을 사용해 타입 정의하기
타입스크립트에서는 원하는 타입을 선언하여 사용할 수 있습니다.
이번 프로젝트에서는 아래와 같이 똑같은 변수를 가지는 함수의 타입을 커스텀 타입으로 정의하여 사용하였습니다.
```ts
//Listener는 함수 타입으로 items라는 배열을 매개변수로 받는다. 반환 타입은 어떤 것이든 상관없습니다.
type Listener = (items: Project[]) => void;
```
공식 핸드북에서는 우선적으로 interface를 사용해 타입을 선언할 것을 권장하고 있으며 그 다음으로 type을 사용하는 것을 권장합니다.

## 참고
[공식 핸드북 - 타입 정의하기](https://www.typescriptlang.org/ko/docs/handbook/typescript-in-5-minutes.html#%ED%83%80%EC%9E%85-%EC%A0%95%EC%9D%98%ED%95%98%EA%B8%B0-defining-types)
