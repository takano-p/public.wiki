```
class TreeItem(object):
    def __init__(self, data):
        self.data = data
        self.children = []

    def __iter__(self):
        yield self
        for ch in self.children:
            for e in ch:
                yield e

a = TreeItem('a')
b = TreeItem('b')
c = TreeItem('c')
d = TreeItem('d')

a.children.append(b)
b.children.append(c)
b.children.append(d)

for e in a:
    print e.data
```