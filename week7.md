'''

data3 = open("w6_group.txt").read()

'''

data3 = open("w6_list.txt").read()

print(data3)

'''

group = data3.splitlines()

1#print(len(group))

result_g = []

registered = []

for line in group:

#去除每一行最後的空白成員

sline = line.split(",")

#print(sline )

#再將各組切成個別成員

for m in sline:

    result_g.append(m)
print(result_g)

'''

registered = data.splitlines()[:-1]

'''