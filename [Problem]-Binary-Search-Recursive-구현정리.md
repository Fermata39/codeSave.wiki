1. bin Search 를 recursive 로 구현할 때 필요한 것 
- mid index 값을 구하는 것
- recursive 종료조건 명시
- target 을 값을 찾을 때와 찾지 못할 때 분기

2. 구현 사항
<pre><code>
 private static int binSearchRec(int low, int high, int target) {

        if (low > high || low < 0 || high > arr.length) { // 종료조건
            return -1;
        }

        int mid = (low + high) / 2; //mid index 구하기

        if (arr[mid] == target) { // target 이 일치할 때
            return mid;
        } else if (target < arr[mid]) { target 값이 일치하지 않을 때
            return binSearchRec(low, mid-11, target);
        } else {
            return binSearchRec(mid + 1, high, target);
        }

    }
</code></pre>

- target 값을 찾지 못할 경우 mid 의 index를 이동시켜 값을 찾게 됨
