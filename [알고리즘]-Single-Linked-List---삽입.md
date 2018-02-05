1. 정의
single linked list 에서 삽입의 의미는 
새로 추가된 노드는 반드시 head 의 정보를 알아야 한다
why?
새로 추가된 노드는 그 linkedlist 의 첫번째 node 이기 때문에

2. 구현
<pre><code>
Node node = new Node(3);
node.next = head;
head = node;
</code></pre>
