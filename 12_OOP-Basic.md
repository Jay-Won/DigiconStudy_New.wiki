## 객체 지향(Object Oriented)?

객체 : 물리적으로 존재하거나 추상적으로 생각할 수 있는 것. (=자신의 '속성'을 가지고 있는 것.) -> '속성'과 '동작'으로 이루어져 있다.  
*   자바에서 속성은 Field,  동작은 Method.  
*   자바는 이러한 객체 지향(Object-Oriented) 방식.  

For e.g., 붕어빵이라는 객체를 만들려면 설계도가 필요하므로 자바에서는 'Class'라는 설계도를 생성해야 함.   
     -> 12_OOPBasic 프로젝트의 Dog클래스 참조. 속성(Field 내 값)과 기능(Method 즉 void 사용한 함수)를 정의해줌.   
일단 Dog라는 클래스를 만들고, 속성(Field)를 그 클래스 내에 정의한 뒤에, 다른 클래스에서 Dog클래스를 참조하여 강아지 객체를 만들고 싶은 경우

`Dog d1 = new Dog();` <- 이런 식으로 Dog클래스의 새로운(new) 객체인 강아지 d1(Dog d1)을 만들어 냄. = 새로운 객체 d1이 메모리 용량을 차지하게 됨.

***
12-OOPBasic_pr의 예제 EX01_01에서 볼 수 있듯이, 한 Class의 [이름]은 public class [이름] 부분이랑 동일하기만 하면 됨.   
클래스 내에 public을 제외한 다른 class(예제에서는 Car)처럼 또 다른 클래스를 만들 수 있음(=약식. 가능하면 새 클래스 만들어서 하는게 좋을듯.)

// 파란색 변수 : 전역변수. 전역적으로 사용할 수 있는 변수.  
// 갈색 변수 : 지역변수. (본인이 있는) 특정 메소드 내에서만 사용되는 변수.

***
OMain2의 사람 만들기+자기소개 부분에서 볼 수 있지만, 새 객체는 반드시 'new'를 사용해야 한다. (Human h2 = h1 이런식으로 하면 주소값이 동일함, 즉 같은 개체가 됨. => h1과 h2에 저장된 주소값이 같다, 그럼 heap영역에 저장된 불러오는 객체도 같다. 내용 수정도 h1과 h2가 공유해버리므로 X.)

***
**Practice 01_03**
1. 'private' => 은닉화(=캡슐화). private가 써있는 클래스(현 예제에서는 Car03 을 벗어나서는 그 필드의 내용(speed과 colour)을 사용할 수 없음. 같은 패키지라도 산관없고 오직 그 클래스 안에서만!) 

2. Getter and Setter - 클래스 예제 Car3에서  
```javascript
public String getColour() {
	return colour;
public void setColour(String colour) {       <<= void 들어감.    
	this.colour = colour;          <<= this.colour의 의미 - '이' 클래스 의 colour다, 라는 의미. 즉, private 내의 colour와 같은것을 뜻하게 됨.
```

쉽게 생각해서, private로 캡슐화 된 필드 정보에 직접 접근할 수 없게 되니, getter(캡슐화된 정보를 return값으로 반환해주는 애)와 setter(캡슐화된 정보를 세팅해주는 애)로 우회해서 접근하는 개념.   
-> 그래서 왜 쓰는데? = 중요한 정보가 외부의 잘못된 접근으로 손상되어 객체가 손상되는 것을 막기 위해서!

***
**Practice 01_06**
```Javascript
class Car06{
	private String colour ;
	private int speed ;

	public Car06(){		// note 0. 생성자
		colour = "빨강";						
		speed = 1;
	}
	public String getColour() {
		return colour;
	}
	public int getSpeed() {
		return speed;
	}
}
public class EX01_06 {
	public static void main(String[] args) {
		Car06 myCar1 = new Car06();     // <-note 1. 이렇게 객체를 만들었을 때, 자동으로 생성.
		Car06 myCar2 = new Car06();
		System.out.println("자동차 1 색상은 : " + myCar1.getColour() + " 속도는 " + myCar1.getSpeed());
		System.out.println("자동차 2 색상은 : " + myCar2.getColour() + " 속도는 " + myCar2.getSpeed());	
	}
}
```
**생성자(Constructor)란?**  : 위처럼 클래스 이름과 메소드 이름이 동일한 경우.
객체를 생성할 때, 호출하지 않아도 자동으로 호출됨(위 note 1 참조).    
객체 생성 시 자동으로 호출된 애(note 0)는 눈에 보이지 않을 뿐(착한 사람한테만 보임), 저 자리에 자동으로 생성되어 있다고 보면 됨.
그래서 위의 예제처럼 생성자 내에서 colour와 speed의 값을 세팅할 경우, note1에서 생성된 객체에 영향을 끼침.














