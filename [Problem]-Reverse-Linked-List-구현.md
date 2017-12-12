# Reverse Linked list 구현

1. 필요조건:
> * 1) linked list 를 순회할 현재 node; cur
> * 2) linked list 를 현재 node 를 움직일 노드; next
> * 3) linked list 의 이전 노드를 기억할 노드; prev

2. 구현시 생각해야 할 것
> * 현재 노드가 list 를 순회할 때 이전 노드를 어떻게 저장할 것인가
> * 현재 노드가 list 를 순회할 때 다음 노드로 이동은 어떻게 할 것인가

3. 코드

<pre><code>
public void reverse() {
        // ToDo
        Node cur = head; // list 를 순회할 노드
        Node next = null; // list 의 다음 노드를 가리킬 노드
        Node prev = null; // list 의 이전 노드를 기억할 노드
        
        while(cur != null){
            next = cur.next; // cur 가 이동할 다음 노드를 저장 
            cur.next = prev; // cur의 다음노드를 이전노드로 가리킴 (reverse-cur.next 값이 변경됨, 다음 노드 이동때 next 노드가 필요)
            prev = cur; // cur node의 현재 정보를 prev node 에 저장
            cur = next; // cur 노드는 다음 node 를 가리킴
        }
        
        head = prev;
}
</code></pre>