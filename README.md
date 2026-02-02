# Python-pgm-for-putting-positive-and-negative-numbers-in-sep-list

NumList = []
Positive = []
Negative = []

Number = int(input("Please enter the Total Number of List Elements : "))
for i in range(1, Number + 1):
    value = int(input("Please enter the Value of %d Element : " %i))
    NumList.append(value)

for j in range(Number):
    if(NumList[j] >= 0):
        Positive.append(NumList[j])
    else:
        Negative.append(NumList[j])

print("Element in Positive List is : ", Positive)
print("Element in Negative List is : ", Negative)


Output-

Please enter the Total Number of List Elements : 6
Please enter the Value of 1 Element : 20
Please enter the Value of 2 Element : 40
Please enter the Value of 3 Element : 60
Please enter the Value of 4 Element : 80
Please enter the Value of 5 Element : 100
Please enter the Value of 6 Element : 120
Element in Positive List is :  [20, 40, 60, 80, 100, 120]
Element in Negative List is :  []
