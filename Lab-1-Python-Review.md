# Lab Goals
This Goal of this lab was to review of python basics such as:
- Python Syntax
- Markdown
- Formatted Printing
- Loops
- Conditionals
- Functions
- Basic Plotting

## Overview
In this lab we reviewed basic python syntax, functions, plotting, and other python basics

### Python Syntax
Edited print statements and simple calculations to ensure proper syntax.
```python
myage = 19
print (f"My age is {myage}")

from math import pi,cos
angle = pi/4.0
print(cos(angle))
```

### Lists
Practiced creating lists and printing out certain elements of the lists.
```python
sub_1 = []
sub_1.append('One')
sub_1.append('Two')
sub_1.append('Three')

sub_2 = []
sub_2.append(1)
sub_2.append(2)
sub_2.append(3)

newlist = [sub_1, sub_2]
print(newlist)
```

### Loops
Practiced with for and while loops to cycle through data.
```python
list = []
for num in range(0,1000):
  list.append(num*13)
print(list)
len(list)

total = 0
num = 0
while total + num <= 100:
  total += num
  num += 3


print(total)
```

### Basic Plotting
Plotted three graphs based on solution to a kinematics problem.
![image](https://github.com/user-attachments/assets/2bbe679b-6344-48fb-be1d-9999668b8d9e)