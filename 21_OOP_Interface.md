# 21. Interface
API와 비슷한 개념. 객체와 객체를 연결해주는, 혹은 관련지어주는 **매개체**.   
***
interface 예약어로 만들고, 다른 클래스에서 인터페이스를 구현하려면 :      
클래스의 경우에는 extends를 사용해서 '상속'받지만, interface의 경우에는 implement를 사용해서 '구현'한다고 함.      
interface에는 일반적인 메소드를 넣을 수 없다. interface에 들어가는 모든 메소드는 추상메소드이기때문에, 그걸 구현하는 아래의 클래스는 interface안의 모든 메소드를 강제적으로 구현해야만 한다.     
interface 또한 추상화된 개념이므로, 얘를 사용해서는 객체를 만들 수 없다.

default 메소드 : 추상화된 개념 바탕의 interface 예약어 안에서도, default를 붙힌다면 반드시 사용하지 않아도 됨. = 필요한 클래스에만 override 할 수 있다. OIMain1 참조.    

***
다형성(Polymorphism)이란? : 오버워치 궁극기 Q 같이, 버튼은 같지만 객체에 따라 결과값이 달라지는 것.   
E.g.OIMain3번 참조. Coffee3이라는 인터페이스 안에 coffee(잔이라고 생각하자) 객체를 넣고, 그 객체 안에 또 경우에 맞춰서 종류별 커피를 집어넣어서, 모든 커피에서 coffee.name/coffee.price등으로 기능을 사용할 수 있게 된다.



