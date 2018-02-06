1. 정의: 

공통 기능이 반복적으로 구현 필요 + 각 class 별 구현 필요
공통된 기능과 개별 기능 구현이 필요한 경우 코드의 중복성이 증가하게 된다
이럴 때 templet 패턴을 이용하게 되면
- 상위클래스 : 공통기능 구현
- 하위클래스 : 개별 기능 구현
> - 상위클래스에선 공통의 기능만 구현하면 되고, 하위 클래스들은 각각 자신의 맞는 개별 기능을 구현하게 되서 
중복 코드가 줄고 코드의 간결화가 높아짐

2. 구현사항
- 자동차(Car) 는 공통 기능을 갖고 있는 클래스
- AutoCar 는 오토 기능을 갖고 있는 클래스
- MenualCar 는 수동 기능을 갖고 있는 클래스 
> - AutoCar / MenualCar 는 Car 에 대한 공통기능을 갖고 있지만 개별적으로 고유의 기능들을 가지고 있음

3. 구현

> 1) Car 
<pre><code>
public abstract class Car {
    public void startCar(){
        System.out.println("시동을 겁니다"); // 공통기능-1
        startUp(); // 개별기능
        playGo(); // 개별기능
        System.out.println("안전 운전 하세요"); //공통기능-2
    }

    abstract public void startUp();
    abstract public void playGo();

}
</code></pre>

> 2) AutoCar
<pre><code>
public class AutoCar extends Car{

    @Override
    public void startUp() {
        System.out.println("버튼으로 시동을 겁니다"); // AutoCar 의 시동기능
    }

    @Override
    public void playGo() {
        System.out.println("D 로 넣고 움직입니다"); // AutoCar 의 출발기능
    }
}
</code></pre>

> 3) MenualCar
<pre><code>
public class MenualCar extends Car{

    @Override
    public void startUp() {
        System.out.println("키로 시동을 겁니다"); // MenualCar 의 시동기능
    }

    @Override
    public void playGo() {
        System.out.println("중립으로 넣고 움직입니다"); // MenualCar 의 출발기능
    }
}
</code></pre>

> 4) CarMain
<pre><code>
public class CarMain {

    public static void main(String[] args) {
        Car auto = new AutoCar(); // AutoCar 객체 생성
        Car menual = new MenualCar(); // MenualCar 객체 생성

        auto.startCar();
        System.out.println();
        menual.startCar();
    }
}
</code></pre>