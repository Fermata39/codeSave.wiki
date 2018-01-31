1. 문제: Tree 가 BST 인지 아닌지 구별하는 문제
2. BST 의 정의 
- root 보다 작으면 왼쪽, 크면 오른쪽 으로 노드를 배치 시킴
3. 구현시 필요한 것 
- node 의 data 가 작으면 왼쪽 크면 오른쪽의 기준을 어기면 false 리턴
4. 구현

<pre><code>
boolean checkBstRec(Node root, int min, int max){
        if(root == null){ // 노드가 없으면 BST
            return true;
        }
        
        if(root.data <= min || root.data >= max){ // 현재 node가 최소값 보다 작으면 false / 최대값 보다 크면 false
            return false;
        }
        
        boolean left = checkBstRec(root.left,min,root.data); // node 를 왼쪽으로 이동
        boolean right = checkBstRec(root.right,root.data,max); // node 를 오른쪽으로 이동
        
        return left && right;
    }
</code></pre>