# maximum-and-minimum-element-of-a-list-
list=list(map(int,input().split()))
min=list[0]
max=list[0]
for i in list:
    if i>max:
        max=i
    if i<min:
        min=i
print("The maximum element of list is:",max)
print("The minimum element of list is:",min)
