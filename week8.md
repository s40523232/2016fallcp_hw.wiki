如何使用SciTE
1.data2 = open("w6_group.txt").read()  讀取資料

2.1#print(data2)  列印

3.group = data2.splitlines()  空格斷開

4.2#print(group)  列印

5.3#print(group[0]) result_g = []  列印第1組

6.for i in group: 4#print(i)  迴圈

7.5#print(i.split(",")[:-1])  刪除後面,
  for j in i.split(",")[:-1]:
  result_g.append(j)
  print(result_g)

8.data3 = open("w6_list.txt").read() registered = data3.splitlines()[:-1] print(registered)  開啟修課名單

9.for m in registered: if m not in result_g: print(m) 找出沒加入組別的學生

虎尾的空氣品質不好,建議多走路,騎腳踏車,少騎機車.騎車記得戴安全帽!

