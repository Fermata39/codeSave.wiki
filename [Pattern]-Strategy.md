1. 정의: 
상속될 기능이 만약 변경이 자주되는 것이라면 
변경되는 기능을 추상화 시키고(interface) 이를 구성하는 구현 class 를 따로 두어 
유연하게 적용 시키며 중복 코드를 없애는 패턴

2. 구현 사항

- Fly (날다) 의 기능은 나는 새(pigeon) 못 나는 새(duck) 이렇게 구분 될 수 있다
이와 같은 구현 부분은 새라는 category 에서는 대상에 따라 변경될 수 있기 때문에
Fly 라는 기능을 추상화 시키고 그에 대한 구현클래스를 분리해 둠(CanFly , NoFly)

![](https://github.com/Fermata39/doc/blob/master/img/strategy%20pattern.png)

3. code

> 1) main
<pre><code>
 public static void main(String[] args) {

        Animal a = new Tiger();
        a.eat();
        a.sleep();
        a.walk();

        System.out.println();
//        Animal pigeon = new Pigeon(new CanFly());
        Animal pigeon = new Pigeon();
        pigeon.eat();
        pigeon.walk();
        pigeon.sleep();
        pigeon.fly();

        System.out.println();
//        Animal duck = new Duck(new NoFly());
        Animal duck = new Duck();
        duck.eat();
        duck.walk();
        duck.sleep();
        duck.sleep();
        duck.fly();

    }

</code></pre>

> 2) tiger
<pre><code>
public class Tiger extends Animal {

    @Override
    public void walk() {
        System.out.println("호랑이 처럼 걷는다");
    }

    @Override
    public void eat() {
        System.out.println("호랑이 처럼 먹는다");
    }

    @Override
    public void sleep() {
        System.out.println("호랑이 처럼 잔다");
    }
}
</code></pre>

> 3) pigeon
<pre><code>
public class Pigeon extends Animal {

//    Fly fly;

    public Pigeon(){
        fly = new CanFly(); // 비둘기는 날수 있기 때문에 CanFly 구현클래스로 객체를 생성
    }

    public Pigeon(Fly fly){
        fly = fly;
    }

    @Override
    public void walk() {
        System.out.println("비둘기 처럼 걷는다");
    }

    @Override
    public void eat() {
        System.out.println("비둘기 처럼 먹는다");
    }

    @Override
    public void sleep() {
        System.out.println("비둘기 처럼 잔다");
    }

    @Override
    public void fly() {
        fly.fly();
    }
}
</code></pre>

> 4) Duck
<pre><code>
public class Duck extends Animal{


    public Duck() {
        fly = new NoFly(); // 오리는 날수 없기 때문에 NoFly 구현클래스로 객체를 생성
    }

    public Duck(Fly fly) {
        fly = fly;
    }

    @Override
    public void walk() {
        System.out.println("오리 처럼 걷는다");
    }

    @Override
    public void eat() {
        System.out.println("오리 처럼 먹는다");
    }

    @Override
    public void sleep() {
        System.out.println("오리 처럼 잔다");
    }


    @Override
    public void fly() {
        fly.fly();
    }
}
</code></pre>

> 5) Fly(interface)

<pre><code>
public interface Fly {
    public void fly();
}
</code></pre>

> 6) CanFly
<pre><code>
public class CanFly implements Fly {

    @Override
    public void fly() {
        System.out.println("I can Fly~");
    }
}
</code></pre>

> 7) NoFly
<pre><code>
public class NoFly implements Fly {

    @Override
    public void fly() {
        System.out.println("No Fly~");
    }
}
</code></pre>