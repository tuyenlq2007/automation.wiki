`
# Online Python - List
list = ['a','b','c','d']
#list.pop(1)
#list.extend(list)
#list.remove('b')
#list.insert(1,'b')
#for i in range(0,len(list)):
#    print (list[i])
slice = list[1:3]
#for sli in slice:
    #print(sli)

#create 2D list
def create_2d_grid(rows, cols, value):
    grid = []
    for r in rows:
        row = []
        for c in cols:
            row.append(value)
        grid.append(row)
        
`