1. Comparator 사용이유 : 사용자 class 에 대한 비교를 처리하고 싶을 때 사용

2. 사용방법
- Comparator interface 를 implements 해서 필수 메소드(compare) override 수행
- inner class 로 구현

3. 구현

<pre><code>
1) implements 구현
class Checker implements Comparator<Player> {

    @Override
    public int compare(Player o1, Player o2) {
        if(o1.score == o2.score){
            return o1.name.compareTo(o2.name); // 문자비교시(알파벳 순서)
        }
        return o2.score - o1.score; //숫자 비교시(내림차순)
    }
}

2) inner class 구현
Arrays.sort(player, new Comparator<Player>() {
            @Override
            public int compare(Player o1, Player o2) {
                if (o1.score == o2.score)
                    return o1.name.compareTo(o2.name);
                return o2.score - o1.score;
            }
});
</code></pre>

4. Comparable 과 차이점
- Comparable 과 Comparator 는 서로 비슷한 기능을 수행하는 interface 이지만
Comparator 가 더 보완적임 (String 비교 가능 - comparaTo())