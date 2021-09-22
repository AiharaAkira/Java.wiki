# 기본 생성자

생성자를 한 개도 정의 안 했을 경우에는 자바에서 자동으로 기본 생성자를 제공

```
public class Person {
	private String name;
	String gender;
	private int age;
	private Boolean nightWork;
public Person(){
}
```
​

# 생성자 정의

생성자를 하나라도 정의하면 위의 기본 생성자는 사용할 수 없습니다.

```
public class Person {
	private String name;
	String gender;
	private int age;
	private Boolean nightWork;
	
	


	public Person(String name, int age, Boolean nightWork) {
		super();
		this.name = name;
		this.age = age;
		this.nightWork = nightWork;
		System.out.println("이름: " + name);
		System.out.println("나이: " + age);
		System.out.println("야근: " + nightWork);

	}
```
​

# 오버로딩

파라미터의 구성을 다르게 하면 같은 이름의 메소드를 여러 개 정의

```
public class Person {
	private String name;
	String gender;
	private int age;
	private Boolean nightWork;
	
	


	public Person(String name, int age, Boolean nightWork) {
		super();
		this.name = name;
		this.age = age;
		this.nightWork = nightWork;
		System.out.println("이름: " + name);
		System.out.println("나이: " + age);
		System.out.println("야근: " + nightWork);

	}

	public Person(String name, String gender) {
		super();
		this.name = name;
		this.gender = gender;
		System.out.println("응애");
	}
```
​

​

https://www.codeit.kr/dashboard