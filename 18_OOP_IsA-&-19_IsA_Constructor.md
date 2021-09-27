# 18. 상속(Overriding)
***
원래 있던 클래스의 속성과 기능을 물려받아서 그대로 사용할 수 있게 하는것.    
상속은, 물려받는 클래스가 원래 클래스의 하위개념으로 종속되어 있어야 함.    
e.g. student is a human <- O. 이러한 종속적인 관계(포함되는)가 형성이 되면, 상속관계가 성립된다고 함. (학생은 사람이라는 범주 안에 들어가니까)     
반대로, human is a student <- X (인간은 학생이 아닐수도 있으니)     
이렇게 되면, 없던 내용만 새로 추가해주면 반복작업 할 필요가 없어짐!


기본적으로 상속받는 방법(예시) :       
public class Student extends Human {     
위와 같이, extends 예약어를 사용해서 뒤에 것을 물려받는다, 라고 말을 해줘야 함.


Overriding(재정의,=상속)과 Overloading(파라미터 타입or개수가 다르면 같은 이름의 개체를 여러개 만들 수 있는거) 헷갈리지 말 것.

기능 오버라이딩의 경우, 자동완성으로 기능을 가져오면 @Overriding이라고 나오고 쭉 나옴. Super = 상위 클래스(super class)라는 의미. 하위는 sub class.

---->>>>프로젝트 18의 예시 Student 메모 참조할 것.

***
JaveOOP02 프로젝트의 예시, EX01~04중 주의해야 할 점 :         
* 03의 내용 : 상위클래스의 기본생성자가 없이 오버로딩 생성자만 있는 경우, 하위클래스에서 상위클래스의 오버로딩 생성자와 같은 파라미터를 쓰지 않는다면    
오류가 날 수도 있기 때문에, 상위클래스의 기본생성자는 기본적으로 만들어 놓는것이 절대적으로 좋다.

* 04의 내용 : 상위클래스의 속성이 private로 캡슐화 될 경우, 하위 클래스에서는 캡슐화된 속성에 접근할 수 없다. 왜? private는 '같은 클래스 내'에서만 쓰일 수 있어서. 예제에서는 color속성을 캡슐화했기 때문에, 밑 Sedan클래스에서 color를 setter로 세팅할 수 없음(speed만 setSpeed를 사용 가능)    

* IAMain2의 내용 : 슈퍼클래스 필드 속성이 private로 캡슐화 되어있는 경우, 캡슐화된 속성은 상속을 받을 수 없는게 맞다.
하지만, 슈퍼클래스(예제의 Product 클래스)에 있는 기타 내용들(Getter and Setter, Overloaded method)은 상속이 가능하므로, 본 예제에서는 상속받은 Product의 Setter를 통해 캡슐화 되어있는 슈퍼클래스의 속성에 접근이 가능하다는 뜻.

* 05의 내용 : Protected? -> private보다 약하게, 상속관계가 있으면 접근을 허용하는 것.

***
***

# 19. 상속 + 오버로딩 생성자
객체 생성 시, getter and setter를 사용하는게 아닌 생성할때 값을 넣는(오버로딩 생성자) 방식을 사용하고 싶다면, source탭의 Generate Constructor from Superclass(상위 클래스로부터 오버로딩 생성자 만들기) 기능을 이용할 것.

프로젝트 19의 Car,SportCar,Taxi,Bus의 예시. 아래의 설명 참조할 것. : 
```Javascript
public class Bus extends Car{
	int route;
	
	public Bus() {
		// TODO Auto-generated constructor stub
	}

	public Bus(String model, String num, int route) {    //<-이런 식으로 상위클래스 오버로딩 생성자 만들기+Bus의 새 속성 route 추가
		super(model, num);                           //<-상속받은 부모의 변수 중, 오버로딩 생성자(Parameter있는거)의 속성을 가져옴.
		this.route = route;
		// TODO Auto-generated constructor stub
	}
	
	@Override
	void info() {
		super.info();                       //<-info는 변할 필요가 없으므로, Bus의 추가적인 정보인 route만 아래 추가해주면 됨.
		System.out.println(route);                
	}
```


* EX07의 내용 : "final"의 의미 => 예제처럼 final void 로 하면, 밑에서 오버라이딩(재정의)는 불가능. 하지만 그냥 상속받아서 그대로 사용하는건 가능.

* EX08~09의 내용 : 최상단 "abstract"의 의미 => "추상 클래스"로 만든 것. **추상클래스로는 인스턴스를 만들 수 없다는 것만 기억할 것. **     
              + 추상 메서드(예제의 abstract void work();같은 것들)는, 바디({}<=중괄호)를 가질 수 없다.    
              + 어떤 클래스 내에 추상메서드를 하나라도 가지고 있으려면, 그 클래스는 반드시 추상클래스여야만 한다.            
              + 추상 메서드는 바디를 가질 수 없음. 그렇기때문에, 하위클래스에서 얘를 오버라이드 해서, 하위클래스에서 바디를 넣어주고 기능을 주면 됨. (예시의 트럭 & 세단에 work기능 오버라이드 한거 참조하기)


# 20_OOP_Abstract
"추상"의 개념. 프로젝트 20의 OMain2(Student) 예제 참조. EX08~09와 이어지는 내용임.