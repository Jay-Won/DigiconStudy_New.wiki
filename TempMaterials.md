```Javascript
Espresso2 espresso = new Espresso2();
		Cafelatte2 cafelatte = new Cafelatte2();
		Vanilalatte2 vanilalatte = new Vanilalatte2();
		Frafuccino2 frafuccino = new Frafuccino2();
		
		Scanner kbd = new Scanner(System.in);
		
		System.out.println("주문하실 메뉴의 번호를 입력해주세요.");
		System.out.println("1. 에스프레소  2. 카페라떼  3. 바닐라라떼  4. 프라푸치노  5. 돈이 없어요");
		int num = kbd.nextInt();
		while (true) {
			if (num == 1) {
				espresso.name();
				espresso.price();
			}else if (num == 2) {
				cafelatte.hotOrIced();
				int temp = kbd.nextInt();
				if (temp == 1) {
					cafelatte.name();
					cafelatte.price();
					System.out.println("따뜻한거 드릴게요");
				}else if (temp == 2) {
					cafelatte.name();
					cafelatte.price();
					System.out.println("차가운거 드릴게요");
				}
			}else if (num == 3) {
				vanilalatte.hotOrIced();
				int temp = kbd.nextInt();
				if (temp == 1) {
					vanilalatte.name();
					vanilalatte.price();
					System.out.println("따뜻한거 드릴게요");
				}else if (temp == 2) {
					vanilalatte.name();
					vanilalatte.price();
					System.out.println("차가운거 드릴게요");
				}
			}else if (num == 4) {
				frafuccino.name();
				frafuccino.price();
			}else if (num == 5) {
				System.out.println("그럼 가세요");
			}else {
				System.out.println("메뉴판에 없네요");
			}break;
		}

```