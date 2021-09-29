`
def pile_cubes(m):
    vol, n = 0,0
    while vol<m:
        n += 1
        vol += n**3
    return [None, n][vol==m]
    
print(pile_cubes(1071225)) #46
`