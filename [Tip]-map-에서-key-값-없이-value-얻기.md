1. map 에 저장된 data 를 얻을 때 key 값이 반드시 있어야 하는 건 아니다
2. 키 값 없이 map 에 value 를 얻는 방법
1) map 을 EntrySet 으로 구현

<pre><code>
for (Map.Entry<String, Integer> set : noteMap.entrySet()) {
   if (!magazineMap.containsKey(set.getKey())) {
      return false;
   }
}
</code></pre>

2) iterator 를 이용한 구현
<pre><code>
public static void sampleHash() {
        Set noteKey = noteMap.keySet();
        for(Iterator it = noteKey.iterator(); it.hasNext();) {
            magazineMap.containsKey((String)it.next());
        }
}
</code></pre>