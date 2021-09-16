# Class
> 클래스(Class)란 ‘객체를 정의해 놓은 것’, 또는 클래스는 ‘객체의 설계도 또는 틀’이라고 정의할 수 있습니다. 클래스는 객체를 생성하는 데 사용되며, 객체는 클래스에 정의된 대로 생성됩니다.
> 클래스의 정의 - 클래스란 객체를 정의해 놓은 것.
> 클래스의 용도 - 클래스는 객체를 생성하는데 사용됩니다.

​
# Object
> 객체(Object)의 사전적인 정의는 ‘실제로 존재하는 것’입니다. 우리가 주변에서 볼 수 있는 책상, 의자, 자동차와 같은 사물들이 곧 객체입니다.
> 객체의 정의 - 실제로 존재하는 것, 사물 또는 개념.
> 객체의 용도 - 객체가 가지고 있는 기능과 속성에 따라 다릅니다.
> 객체는 속성(attribute)과 기능(방법, method), 두 종류의 구성요소로 이루어져 있으며, 일반적으로 객체는 다수의 속성과 기능을 가지고 있습니다.

# ​instance

> 클래스로부터 객체를 만드는 과정을 클래스의 인스턴스화라고 하며, 어떤 클래스로부터 만들어진 객체를 그 클래스의 인스턴스라고 합니다.

```
// dog 강아지
		//나이가 3살
		int age = 3;
		//이름이 초코
		String name = "초코";
		//체중이 3.5
		double weight = 3.5;
		
		System.out.println("강아지 나이가" + age);
		System.out.println("강아지 이름이" + name);
		System.out.println("강아지 체중이" + weight);
```

```
public class Dog {

	//필드 선언(속성)
	String name;	// 멤버 변수
	int age;
	double weight;
	
	//기능
	public static void bark() {
		System.out.println("멍");
	}
	
	void printInfo() {
		System.out.println(name);
		System.out.println(age);
		System.out.println(weight);
	}
	
}
```

```
강아지 나이가3
강아지 이름이초코
강아지 체중이3.5
```

source: https://cremazer.github.io/java-Class-and-Object/