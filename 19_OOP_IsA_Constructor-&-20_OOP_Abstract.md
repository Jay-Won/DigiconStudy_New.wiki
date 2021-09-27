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