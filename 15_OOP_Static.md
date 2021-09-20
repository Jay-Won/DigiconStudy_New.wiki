# Static (상수)
말 그대로 정적인 것(상수)이라는 의미. 객체가 아닌 클래스에서 고정되어 있음.    
메모리에서 Stack 영역, Heap 영역 이외에 Static 영역도 있음. Static 명령어를 사용하면 stack/heap이 아니라 전혀 다른 위치인 Static 영역에 정보가 고정되는 것.   


***
프로젝트 15의 OMain 첫번째 예시 :     
* 클래스 부분 - `private String manufacturer = "애플";` <- private라도 이렇게 되어있으면 객체의 parameter를 바꾸면 객체 내용이 바뀜(당연히, 오버로딩 생성자에서 바뀌니까!). 왜냐, 얘는 **변수**니까!    
* `private static final String manufacturer = "애플";` <- 이렇게 static final 명령어를 붙히면, 얘가 **상수**로 변함.    
* `private static final String MAKER = "애플";` <- **상수**는 전부 대문자로 써주는게 관례임!    
* 이런 식으로 상수(예문의 MAKER)를 설정했으면, 기존의 manufacturer(=변수)가 들어가는 부분은 전부 지워줘야 함. 상수인데 변수를 넣으려들면 안되지.
* Plus@ 부분 : 한번 입력된 parameter가 수정되지 못하게 하려면? --->> setter를 없애면 됨! 값을 세팅하는 방법은 두가지(constructor/setter)인데, constructor는 만들 때 쓰는거고, setter는 아무때나 필요할때 특정 값을 바꾸는거. 그럼 setter를 없애면 값 바꿀 방법이 없다. (*기본적으론 constructor, getter and setter 둘 다 만들어두는게 디폴트값이라고 생각하자.*)
* 상수화 시켜놓은 상태(static final MAKER)해둔 상태로 getter and setter를 부르면, setter 자체가 없음.
* 얘는 객체가 아닌 클래스에 고정되어 있으므로, 부르고 싶으면 (객체이름.변수명)이 아니라(Class이름.static이름, 예시에선 Apple.getMaker();) 이런식으로 불러야함. (=클래스 멤버)
***
프로젝트 12의 Ex01_10 참조 :    
```Javascript

class Car10{
	String colour;
	int speed;
	static int count = 0;
	static String Car_Type = "승용차";	// <- 이 클래스의 모든 객체는 승용차 타입이라는 의미.
	
	public Car10() {	//<-생성자. 객체 생성시 자동으로 생성, 즉, 객체 한개 생성시 count++; 가 1번씩 실행됨.
		count++;
	}
	
	
} 

public class EX01_10 {
	public static void main(String[] args) {
		Car10 myCar1 = new Car10();
		System.out.println(myCar1);
		System.out.println("현재까지 생성된 차 : " + myCar1.count);

		Car10 myCar2 = new Car10();
		System.out.println(myCar2);
		System.out.println("현재까지 생성된 차 : " + myCar2.count);
		
		Car10 myCar3 = new Car10();
		System.out.println(myCar3);
		System.out.println("현재까지 생성된 차 : " + myCar3.count);
		
		System.out.println(Car10.count); // <- 이 경우에 myCar1인데 3이 뜨는 이유. count는 static영역에 있고, 
										//		이 static영역에 있는 count값이 객체 생성시 변하는거고,
										//		그렇기때문에 count값은 앞의 객체가 뭐가 됐든 관계 X.
										//		그러므로 myCar1.count나 Car10.count나 동일한 결과값 도출.
		System.out.println(Car10.Car_Type); // <-승용차 타입 결과값.
	}
}

```

***




