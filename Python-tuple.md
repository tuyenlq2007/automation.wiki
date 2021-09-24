`
#Tuples
#is immutable
mytuple = ("banana","apple", "cherry") 
def print_elements(tuple):
    for element in tuple:
        print(element)

print_elements(mytuple)

#sort tuple
print_elements(sorted(mytuple))
`