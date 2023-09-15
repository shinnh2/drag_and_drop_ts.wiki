# 싱글턴 패턴(Singleton pattern)
싱글턴 패턴은 클래스가 하나의 인스턴스만 갖도록 하는, 객체지향 프로그래밍 패턴 중 하나입니다.

# 싱글턴 클래스(Singleton class)
싱글턴 패턴에서 하나의 인스턴스만 갖는 클래스를 싱글턴 클래스라고 합니다.
이렇게 하나의 인스턴스만 갖도록 하기 위해서는 다음과 같은 방법을 활용할 수 있습니다.

- private 생성자를 사용해 접근 제어:
생성자(constructor) 앞에 private를 입력해 해당 클래스의 내부에서만 접근이 가능하고, 여러 인스턴스를 생성하지 않도록 할 수 있습니다.
- static을 활용하여 정적 프로퍼티, 메서드 추가: 
하나의 인스턴스에서 접근과 사용은 가능하도록 정적(static) 프로퍼티와 메서드를 사용합니다.
(정적 메서드란 클래스의 인스턴스 없이 호출이 가능하나 클래스가 인스턴스화되면 호출할 수 없는 메서드를 의미합니다.)
- 인스턴스를 클래스 내부에서 한 번만 생성하고, 자기 자신을 할당하도록 합니다.

아래는 이번 프로젝트에서 프로젝트 상태를 위해 싱글턴 클래스를 만든 예시입니다.
```ts
//프로젝트 상태를 관리하는 싱글톤 클래스 ProjectState
class projectState {
	private projects: any[] = [];
	private static instance:projectState;//싱글톤 클래스임을 명시하기 위해 자기 자신으로 인스턴스의 타입을 지정한다.

	//싱글톤 클래스이므로 private로 생성자를 설정한다.
	private constructor() {}

	//클래스를 한 번만 호출하도록 해주는 정적 메서드
	static getInstance(){
		if(this.instance) return this.instance;
		this.instance=new projectState();
		return this.instance;
	}

       //....
}

//싱글톤 클래스이고, 정적 메서드를 사용했으므로 인스턴스를 생성하지 않고, 인스턴스를 한 번만 생성해주는 메서드를 호출한다.
const prjState=projectState.getInstance();
```

## 참고
- static : https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Classes/static
- 싱글톤 클래스에 대한 추가 설명: https://velog.io/@shinnh2/Typescript%EC%99%80-%ED%81%B4%EB%9E%98%EC%8A%A4-%EC%8B%AC%ED%99%94-%EC%B6%94%EC%83%81-%ED%81%B4%EB%9E%98%EC%8A%A4-%EC%8B%B1%EA%B8%80%ED%84%B4-%ED%8C%A8%ED%84%B4



