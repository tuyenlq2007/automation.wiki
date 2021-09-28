`
def multi(*args):
    sum = 1
    for value in args:
       sum *=value
    return sum
print(multi(2,3))
`