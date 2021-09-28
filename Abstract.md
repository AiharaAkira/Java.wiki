# abstract class

abstract란 한국어로는 추상으로 번역된다. 이에 대한 정의는 뒤에서 내리도록 하고 지금 단계에서는 abstract라는 것이 상속을 강제하는 일종의 규제라고 생각하자. 즉 abstract 클래스나 메소드를 사용하기 위해서는 반드시 상속해서 사용하도록 강제하는 것이 abstract다. 클래스 를 상속한 하위 클래스를 만들고 추상 메소드를 오버라이드해서 내용있는 메소드를 만들어야 한다. 

​

# abstract method

메소드 의 선언 부분에는 abstract라는 키워드가 등장하고 있다. 이 키워드는 메소드 b는 메소드의 시그니처만 정의 되어 있고 이 메소드의 구체적인 구현은 하위 클래스에서 오버라이딩 해야 한다는 의미다. 이렇게 내용이 비어있는 메소드를 추상 메소드라고 부른다. 추상 메소드를 하나라도 포함하고 있는 클래스는 추상 클래스가 되고, 자연스럽게 클래스의 이름 앞에 abstract가 붙는다. 


추상 클래스에는 추상 메소드가 아닌 메소드가 존재할 수 있다.
​

추상 클래스 를 인스턴스화하면 오류가 발생한다. 그것은 추상 클래스는 구체적인 메소드의 내용이 존재하지 않기 때문에 인스턴스화시켜서 사용할 수 없기 때문이다

```

public abstract class Hero {
//	추상클래스는 객체생성 불가
	String name;

	public Hero() {
	}

	public Hero(String name) {
		super();
		this.name = name;
	}

	abstract void attack();
}

 class SuperMan extends Hero {
	public SuperMan() {
		// TODO Auto-generated constructor stub
	}
	
	public SuperMan(String name) {
		super();
		this.name = name;
	}
	
	@Override
	void attack() {
		System.out.println("아이레이저 공격");
	}
}

class IronMan extends Hero {
	
	public IronMan() {
		// TODO Auto-generated constructor stub
	}
	
	public IronMan(String name) {
		super();
		this.name = name;
	}
	@Override
	void attack() {
		System.out.println("아이언맨 공격");
	}
}

class Hulk extends Hero {
public Hulk() {
	// TODO Auto-generated constructor stub
}	
	
	public Hulk(String name) {
		super();
		this.name = name;
	}
	@Override
	void attack() {
		// TODO Auto-generated method stub
		System.out.println("헐크 공격");
	}
}
```

```
public class OAMain {

	public static void main(String[] args) {
		
		//영웅
//		공격기능 void attack(); 은강제
//		영웅이라면 다 공격이 가능해야 한다.
		
		// 슈퍼맨
		SuperMan superMan = new SuperMan("슈퍼맨");
		superMan.attack();
		// 아이언맨
		IronMan ironMan = new IronMan("아이언맨");
		ironMan.attack();
		// 헐크
		Hulk hulk = new Hulk("헐크");
		hulk.attack();
	}

}
```

https://opentutorials.org/course/1223/6062