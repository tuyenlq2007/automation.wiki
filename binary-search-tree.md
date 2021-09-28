`
sorted_array = [1,3,5,7,9,10]
def bst(sorted_array, pilot):
    if len(sorted_array)==1:
        return False
    middle = int(len(sorted_array) / 2)
    print(sorted_array[middle])
    if sorted_array[middle]==pilot:
        return True
    if pilot < sorted_array[middle]:
        return bst(sorted_array[0:middle], pilot)
    else:
        return bst(sorted_array[middle:len(sorted_array)], pilot)
    
print (bst(sorted_array, 3))


`