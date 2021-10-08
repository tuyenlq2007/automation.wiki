Advanced List Sort
Create a function that takes a list of numbers or strings and returns a list with the items from the original list stored into sublists. Items of the same value should be in the same sublist.

Examples
advanced_sort([2, 1, 2, 1]) ➞ [[2, 2], [1, 1]]

advanced_sort([5, 4, 5, 5, 4, 3]) ➞ [[5, 5, 5], [4, 4], [3]]

advanced_sort(["b", "a", "b", "a", "c"]) ➞ [["b", "b"], ["a", "a"], ["c"]]
Notes
The sublists should be returned in the order of each element's first appearance in the given list.

`
# Online Python compiler (interpreter) to run Python online
# Write Python 3 code in this online editor and run it.
arr=[5,1,4,3,3,5]

def insertsort(arr):
    for i in range(1, len(arr)):
        key=arr[i]
        j=i-1
        while j>=0 and key<arr[j]:
            arr[j+1]=arr[j]
            j-=1
        arr[j+1]=key
        
insertsort(arr)

def same(arr):
    crr=[]
    brr=[]
    key=arr[0]
    brr.append(key)
    for i in range(1,len(arr)):
        if arr[i] == key:
            brr.append(key)
        else:
            key=arr[i]
            crr.append(brr)
            brr=[]
            brr.append(key)
    crr.append(brr)
    return crr

for ar in same(arr):
    for a in ar:
        print(a)
        
        


`