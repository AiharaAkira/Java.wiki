# 캡슐화

> 자바의 특성 중 정보 은닉(Information Hiding)의 특성을 고려한 방식입니다.
> 캡슐화는 객체의 필드, 메소드를 하나로 묶고, 실제 구현 내용을 감추는 것을 말한다. 외부 객체는 객체 내부의 구조를 알지 못하며 객체가 노출해서 제공하는 필드와 메소드만 이용할 수 있다.
> 캡슐화 하는 이유는 외부의 잘못된 사용으로 인해 객체가 손상되지 않도록 하는데 있다.


```
class Car5 {

	// 은닉화

	private int speed;// 전역변수

	public int getSpeed() {
		return speed;
	}

	public void upSpeed(int value) {
		
		

		if (speed + value > 300) {
			speed = 300;
		}

		else {
			speed += value;
		}

		System.out.println("현재 속도 >> " + speed);
	}

	public void downSpeed(int value) {
		if (speed - value < 0) {
			speed = 0;
		}

		else {
			speed -= value;
		}

		System.out.println("현재 속도 >> " + speed);
	}

	public void setSpeed(int speed) {
		 
			this.speed = speed;
		
		

	}
}

public class EX01_05 {

	public static void main(String[] args) {
		Car5 mycar = new Car5();

		System.out.println(mycar.getSpeed());

		mycar.upSpeed(100);
		mycar.upSpeed(150);
		mycar.upSpeed(150);

		
		mycar.downSpeed(100);

		mycar.downSpeed(1000);

	}
}

```
# Getter/Setter Method

> 클래스의 멤버 변수를 private형으로 구현을 하고 이 멤버 변수에 대한 read/write는 각각 getter/setter 메서드를 통해 처리하도록 구현을 합니다.
> getter/setter 사용시, 클래스 외부에서는 멤버 변수로 접근이 불가능하고 오직 메서드를 통한 read/write만 가능해집니다.

```
0
현재 속도 >> 100
현재 속도 >> 250
현재 속도 >> 300
현재 속도 >> 200
현재 속도 >> 0
```