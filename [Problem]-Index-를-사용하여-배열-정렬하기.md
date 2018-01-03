문제 : 사람의 나이 값을 가진 배열을 정렬하기 (log n 으로 구현)

1. 생각할 것: 보통 sort 는 nlogn or logn^2 이 많이 있음
2. Hint: 배열의 index를 이용해서 sorting
3. 구현:
> * 1. 나이 범위의 배열을 생성 
sample> int[] cntArr = new int[100] // 0~100 살까지 범위를 둔 것임
> * 2. sorting 할 배열을 search 해서 나이배열에 index를 count 시킴
> * sample> sorting arr: arr age arr: cntArr

<pre><code>
private static void ageSort(int[] arr) {
   for(int p:arr)
      cntArr[p]++;
}
</code></pre>

> * 3. 나이배열(cntArr) 을 search 해서 작은 값을 sorting 배열(arr)에 처음부터 넣음

<pre><code>
int index = 0;
for(int i=0; i<cntArr.length;i++){ 
// 나이배열을 (cntArr) searching
   for(int k=0; k<cntArr[i]; k++){ 
// 나이배열에 index 에 없는 경우 바로 상위 loop 로 이동 아니면 sorting 배열에 값 저장
       arr[index] = i; 
// i: index 순서 그 자체가 나이이다
       index++;
  }
}
</code></pre>

위와 같이 수행하면 이중 for문이기 때문에 O(n2)일것 처럼 보이지만 
중첩 for문은 실제 index 값이 있는 경우에만 저장하는 코드만 있기 때문에 
시간 복잡도와 연관이 없다


