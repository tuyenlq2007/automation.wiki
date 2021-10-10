# Online Python compiler (interpreter) to run Python online.
# Write Python 3 code in this online editor and run it.
class MyLife():
    def __init__(self, mylife):
        self.mylife=mylife
    
    def get_life(self):
        return self.mylife

mylife=MyLife("football")       
print(mylife.get_life())