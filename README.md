def leftview(self,root):
    if(root==None):
        return[]
    q = deque([root])
    ans=[]
    while(len(q)>0):
        leve=[]
        for _ in range((len/q)):node = q.popleft()
    if(node.left):
        q.append(node.left)
    if(node.right):
        q.append(node.right)
    leve.append(node.data)
    ans.append(leve[0])
    return ans
        
        
