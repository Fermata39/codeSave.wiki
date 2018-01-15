1. 문제: 입력된 문자열에 대하여 unique 한지 판단하는 것
2. 생각해볼 것: 
어떤 형태로 입력 받은 각각의 문자열의 구성요소를 index 로 표시할 것인가?
3. 구현형태:
- int 배열[26] : 알파벳의 갯수는 26개니까
- int 배열의 순서대로 abcd... 의 index 가 생성되었다고 생각
- 무조건 문자열은 low case로 치환
- char 형태로 하나씩 요소를 가져올 때 입력된 문자 요소로 바로 index searching
- searching 된 index 에 1 이 있으면 false 아니면 true 유지
4. 코드

<pre><code>
   private static void isUniqChar(String s) {

        int[] chars = new int[26];
        boolean flag = false;

        s = s.toLowerCase();

        for (char c : s.toCharArray()) {
            if (chars[c - 'a'] == 1) {
                System.out.println("flag: " + flag);
                return;
            } else {
                chars[c - 'a']++;
            }
        }

        flag = true;

        System.out.println("flag: " + flag);


    }
</code></pre>
