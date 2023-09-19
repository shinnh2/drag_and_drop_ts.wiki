# enum타입
타입스크립트의 enum은 이름처럼 열거해서 사용하는 타입입니다.
```ts
enum FruitId={APPLE=1, BANANA, KIWI="rottenKiwi"};

const fruit1={
  fruitId:FruitId.APPLE //1
}
const fruit2={
  fruitId:FruitId.KIWI //"rottenKiwi"
}
```
이렇게 변수를 열거하여 쉽게 사용할 수 있게 합니다.<br/>
따로 지정하지 않으면 숫자 0부터 나타내며, 지정하면 지정한 값을 나타냅니다.
참고로 꼭 대문자로 작성할 필요는 없고,
다른 숫자로 대체하거나 꼭 숫자가 아닌 다른 값도 가능합니다.

## 예시
이번 프로젝트에서는 개별 프로젝트의 상태가 active, finished 둘 중 하나기 때문에 이를 enum 타입으로 표현했습니다.
```ts
//enum 타입 선언
enum ProjectStatus {
	Active,
	Finished,
}
//Project 클래스
class Project {
	constructor(
		public id: string,
		public title: string,
		public description: string,
		public people: number,
		public status: ProjectStatus //생성한 enum 타입 사용
	) {}
}
//ProjectState 클래스
class ProjectState {
        //...
        //새 프로젝트를 추가하는 메서드
	addProject(title: string, description: string, numOfPeople: number) {
		const newProject = new Project(
			Math.random().toString(),
			title,
			description,
			numOfPeople,
			ProjectStatus.Active //새로 추가된 프로젝트의 기본 타입은 active로 설정
		);
		//...
	}
        //...
}
```

## 참고
🔗[공식 핸드북 - enum 타입](https://www.typescriptlang.org/ko/docs/handbook/enums.html#handbook-content)
🔗[블로그](https://velog.io/@shinnh2/Typescript%EC%9D%98-%EA%B8%B0%EB%B3%B8-%ED%95%B5%EC%8B%AC-%ED%83%80%EC%9E%85#span-stylecolor3178c62-enum-%ED%83%80%EC%9E%85span)
