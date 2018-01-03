1. mask 사용방법
- 특정 bit 에 대한 확인이 필요한 경우 사용하면 유용한 방법
- 사용방법
<pre><code>
private static void isPowerOf2(int n) {
        int mask = 1 << n; // n 번째 에 대한 bit를 mask 하는 수가 나온다
        // sample n 이 2 이면 실제 수는 4가 찍히게 된다
        System.out.println("mask: " + mask);
        System.out.println("n: " + n);
}
</code></pre>

2. 2의 배수 check
- 2의 배수는 보통 
100 (4)
1000 (8)
10000 (16)
위와 같이 특정 pattern 을 가지게 됨
이 때 -1 을 해주게 되면 
11(3)
111(7)
1111(15)
이 수와 & 연산을 수행할 경우 0이 될 경우 2의 배수라고 생각 하면 된다 

<pre><code>
private static boolean isPowerOf2(int n) {
       return (n & (n-1) == 0;
}
</code></pre>

3. bit 수 check 하기
- 두 수에 대한 bit 수의 차이를 구할 때 필요
- 두수의 차이를 구할 때 는 ^ (exclusive or) 이용 diff 를 찾은 후
- 차이가 나는 bit수를 count 함

<pre><code>
       
        int diff = a ^ b; // bit 차이 구함
        int count = 0;

        while (diff != 0) {
            diff = diff & (diff-1); 
            count++;
        }

        return count;
</code><pre>