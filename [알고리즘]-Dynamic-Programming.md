# 동적 프로그래밍

* 필요조건
> 1. 점화식 생성 (동적 프로그램을 위한 Divide Conquer) 
> 2. memoizaton 을 위한 cache 저장공간
> 3. 재귀함수 (Top-Dow 방식 풀이)

* 구현시 생각해야 할것
1. 어떤 방식으로 점화식을 구분 할 것인가?
> * sample) 피보나치 수열
2. cache 에 저장된 확인 및 새로운 값 저장
> * Dynamic 프로그램에서 cache 를 보통 배열로 선언
> * key-value 형태로 구현됨 (key-배열의 index , value-배열에 저장된 값) 
3. 재귀함수의 구현
> * 어떤 때에 재귀함수가 끝날 것인가 (재귀함수 종료조건)
> * 반복호출할 점화식 내용 구현

* 예제코드
<pre><code>
public class Fibonacci_Dynamic {

    public static int[] cache; // memoization 을 위한 저장공간

    public static void main(String[] args) {
        System.out.println("Input num: ");
        Scanner sc = new Scanner(System.in);
        System.out.println("Out1: " + fibonacciRec(sc.nextInt())); // 재귀함수 call
    }

    private static int fibonacciRec(int n) {
        cache = new int[100];

        if (n == 0) { // 종료조건 check-1
            return 0;
        }

        if (n == 1) { // 종료조건 check-2
            return 1;
        }

        if (cache[n] > 0) { // 이미 cache 에 저장되어 있다면 저장된 값을 return
            return cache[n];
        } else { // cache 값에 저장되어 있지 않다면 새로 계산시작
            cache[n] = fibonacciRec(n - 1) + fibonacciRec(n - 2);
            return cache[n]; // 계산이 완료되어 cache 에 저장된 값을 return
        }

    }
}
</code></pre>