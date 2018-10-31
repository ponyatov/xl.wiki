```python
## root class
class Node:
    
    ## construct leaf with value
    ## @param[in] V value
    def __init__(self,V):
        ## primitive value
        self.value = V
        ## nested elements = vector & stack
        self.nest = []
        
    # vector/stack
    
    ## `<<` operator
    def __lshift__(self,obj):
        return self.push(obj)
    
    ## push as stack
    def push(self,obj):
        self.nest.append(obj) ; return self
        
    ## print
    def __repr__(self):
        return self.dump()
    ## full tree dump
    def dump(self,depth=0):
        S = self.pad(depth) + self.head()
        for j in self.nest: S += j.dump(depth+1)
        return S
    ## short header-only dump
    def head(self):
        return '<%s:%s>' % (self.__class__.__name__.lower(),self.value)
    ## left pad with tabs (for tree)
    def pad(self,N):
        return '\n' + '\t'*N
```