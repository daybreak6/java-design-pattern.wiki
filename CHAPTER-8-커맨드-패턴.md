> 커맨드 패턴은 실행될 기능을 캡술화함으로써 기능의 실행을 요구하는 호출자 클래스와 실제 기능을 실행하는 수신자 클래스 사이의 의존성을 제거한다. 따라서 실행될 기능의 변경에도 호출자 클래스를 수정 없이 그대로 사용할 수 있도록 해준다.

![image](https://user-images.githubusercontent.com/24932090/64589880-34e47300-d3e1-11e9-800d-7c9ff23a936f.png)

* Command ：실행될 기능에 대한 인터페이스.실행될 기능을 execute 메서드로 선언함
* ConcreteCommand ： 실제로 실행되는 기능을 구현. 즉, Command 라는 인터페이스를 구현함
* Invoker：기능의 실행을 요청하는 호출자 클래스
* Receiver：ConcreteCommand 에서 execute 메서드를 구현할 때 필요한 클래스. 즉, ConcreteCommand 의 기능을 실행하기 위해 사용하는 수신자 클래스

![image](https://user-images.githubusercontent.com/24932090/64590064-a02e4500-d3e1-11e9-9d5f-243591aaea63.png)