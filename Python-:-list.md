# Menambahkan List
## kode 1

```
a = 'A B C D E F'.split(' ')
z = 'R S T U V W X Y Z'.split(' ')
c = []
print(a)
print(z)
a +=(z)
print(a)
```

hasil

```
['A', 'B', 'C', 'D', 'E', 'F']
['R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z']
['A', 'B', 'C', 'D', 'E', 'F', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z']
```
## kode 2

```
a = 'A B C D E F'.split(' ')
z = 'R S T U V W X Y Z'.split(' ')
c = []
print(a)
print(z)
a.append(z)
print(a)
```

hasil

```
['A', 'B', 'C', 'D', 'E', 'F']
['R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z']
['A', 'B', 'C', 'D', 'E', 'F', ['R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z']]
```

# Lihat lainnya
[[Python]]
