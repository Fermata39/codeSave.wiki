1. Comparator 사용이유 : 사용자 class 에 대한 비교를 처리하고 싶을 때 사용

2. 사용방법
- Comparator interface 를 implements 해서 필수 메소드(compare) override 수행
- inner class 로 구현

<pre><code>
class Checker implements Comparator<Player> {

    @Override
    public int compare(Player o1, Player o2) {
        if(o1.score == o2.score){
            return o1.name.compareTo(o2.name); // 문자비교시(알파벳 순서)
        }
        return o2.score - o1.score; //숫자 비교시(내림차순)
    }
}
</code></pre>