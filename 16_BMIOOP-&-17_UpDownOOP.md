
# 16_BMIOOP

객체지향 개념을 이전 프로젝트 06의 BMI 예제에 대입해서 생각해보는 프로젝트.

클래스간 정보를 주고받는다는 개념?

현실을 반영해서 생각해 볼 필요가 있다.

우선 BMIMain 클래스에, 결과 도출에 관여하는 모든 객체(예제에서는 의사와 손님)을 정의해줌. 그에 따라 클래스 생성.

BMI라는 정보를 구하는데, Doctor의 속성은 알 필요가 없음. 그러므로 Doctor 클래스 내에는 필드 속성 정의할 필요가 없다는 말.

Guest(BMIMain 클래스에서 생성한 객체 Guest g)의 정보를 받아 act1를 시작해야 하므로, public void act1(Guest g)<-(act1을 하는데 Guest g의 정보를 받아서 쓴 다는 뜻)으로 생성해줌.

Guest 속성 내에는, BMI를 구하고 판정하는데 필요한 모든 속성(이름,키,체중,말하는거(입력정보),최종결과)를 필드에 정의해줌.

각 act는 그 act를 행하는 사람(Doctor 또는 Guest)의 클래스 내에 정의해줘야 함.

***
***

# 17_UpDownOOP

객체지향 개념을 이전 UpDown 예제에 대입해서 생각해보는 프로젝트. 순서도로 생각해보면 : 

1. 결과 도출에 관여하는 모든 객체(Player, Enemy, Judge)의 클래스를 생성.
2. Judge의 플레이 시작 메서드 play로 게임 시작
3. enemy의 뽑은 숫자를 알려면 심판에게 Enemy e의 정보가 필요하므로, public void play(Enemy e) { 의 형태로 정보를 받도록 만들어줌. Main에도 e를 받도록 해줄것
4. 이제 enemy의 차례. Enemy의 행동이므로, Enemy 클래스 안에 랜덤 번호 뽑는 메서드 만들기         
@@@@@@@@Extends 예약어 활용@@@@@@@@@@@@
5. 심판이 이제 enemy의 뽑은 정보를 보고 파악. comNum 이라는 애.
6. updown게임 끝날때까지 반복해야하니 while문으로 반복문 써줌.
7. Judge에게, 플레이어가 말한 결과도 필요하니 Player의 정보도 같이 받을 수 있도록 public void play(Enemy e, Player p) { 의 형태로 받을 수 있게 해줌.
8. Player 클래스 내에, 플레이어가 말하는 기능을 스캐너로 만들어줌.(입력할 수 있도록)
9. 판단 및 결과안내의 경우, comNum, playerNum, numTry를 다 파라미터로서 받아서 하도록
result(comNum, playerNum, numTry);
private void result(int comNum, int playerNum, int numTry) {
의 형태로 해줌. result 내의 판단은 이전을 참고해서 반복문 형식으로.
10. break를 어떻게 사용해야 하는가? => 판단 메서드에서의 내용을 true(맞을 때)와 false(틀렸을 때)라는 리턴값을 주도록 한다음,
새로운 if문 속에서 result(3개파라메터)의 결과값이 true일때 break를 넣어주도록 하면 됨.








