옵서버 패턴은 데이터의 변경이 발생했을 경우 상대 클래스나 객체에 의존하지 않으면서 데이터 변경을 통보하고자 할 때 유용하다.  

예) 파일탐색기

> 옵서버 패턴은 통보 대상 객체의 관리를 Subject 클래스와 Observer 인터페이스로 일반화한다.
그러면 데이터 변경을 통보하는 클래스(Concrete Subject)는 통보 대상 클래스나 객체(Concrete Observer)에 대한 의존성을 없앨 수 있다.
결과적으로 옵서버 패턴은 통보 대상 클래스나 대상 객체의 변경에도 Concrete Subject 클래스를 수정 없이 그대로 사용할 수 있도록 한다.

![image](https://user-images.githubusercontent.com/24932090/65011196-a24a5380-d94d-11e9-9d10-d490712fac80.png)

* Observer：데이터의 변경을 통보 받는 인터페이스. 즉, Subject에서는 Observer 인터페이스의 update 메서드를 호출함으로써 ConcreteSubject의 데이터 변경을 ConcreteObserver에게 통보한다.
* Subject：ConreteObserver 객체를 관리하는 요소. Observer 인터페이스를 참조해서 ConcreteObserver를 관리하므로 ConcreteObserver의 변화에 독립적일 수 있다.
* ConcreteSubject: 변경 관리 대상이 되는 데이터가 있는 클래스. 데이터 변경을 위한 메서드인 setState가 있으며 setState에서는 자신의 데이터인 subjectState를 변경하고 Subject의 notifyObservers 메서드를 호출해서 ConcreteObserver 객체에 변경을 통보한다.
* ConcreteObserver：ConcreteSubject의 변경을 통보받는 클래스. Observer 인터페이스의 update 메서드를 구현함으로써 변경을 통보받는다. 변경된 데이터는 ConcreteSubject의 getState 메서드를 호출함으로써 변경을 조회한다.

![image](https://user-images.githubusercontent.com/24932090/65011475-990db680-d94e-11e9-83fc-f20157defac1.png)