# 21. Interface
API와 비슷한 개념. 객체와 객체를 연결해주는, 혹은 관련지어주는 **매개체**.   
***
다형성(Polymorphism)? : 

interface 예약어로 만들고, 다른 클래스에서 인터페이스를 구현하려면 :      
클래스의 경우에는 extends를 사용해서 '상속'받지만, interface의 경우에는 implement를 사용해서 '구현'한다고 함.      
interface에는 일반적인 메소드를 넣을 수 없다. interface에 들어가는 모든 메소드는 추상메소드이기때문에, 그걸 구현하는 아래의 클래스는 interface안의 모든 메소드를 강제적으로 구현해야만 한다.     
interface 또한 추상화된 개념이므로, 얘를 사용해서는 객체를 만들 수 없다.

default 메소드 : 추상화된 개념 바탕의 interface 예약어 안에서도, default를 붙힌다면 반드시 사용하지 않아도 됨. = 필요한 클래스에만 override 할 수 있다. OIMain1 참조.    


