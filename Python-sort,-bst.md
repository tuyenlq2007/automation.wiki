`
#insertsort
arr=[4,3,5,7]
for i in range(0, len(arr)): 
    key = arr[i] 
    for j in range(0,i):
        if arr[j]>key:
            arr[i]=arr[j]
            arr[j]=key
for a in arr:
    print(a) 

#insertsort
arr=[4,3,5,7]
for i in range(0, len(arr)): 
    key = arr[i] 
    j=i-1
    while j >= 0:
        if arr[j]>key:
            arr[i]=arr[j]
            arr[j]=key
        j-=1
for a in arr:
    print(a)


#implement BST
#insert BST
#delete BSR


class TreeNode:
    def __init__(self, data):
        self.data=data
        self.left=None
        self.right=None
    def insert(self,data):
        if data < self.data:
            if self.left is None:
                self.left=TreeNode(data)
            else: self.left.insert(data)
        else:
            if self.right is None:
                self.right=TreeNode(data)
                print(data)
            else:
                self.right.insert(data)
#create BST
root=TreeNode(10)
#insert BST
root.insert(11)
#construction
        

`