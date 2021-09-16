# Getter&Setter 

> 자바의 특성 중 정보 은닉(Information Hiding)의 특성을 고려한 방식입니다.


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