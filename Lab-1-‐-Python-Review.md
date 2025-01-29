# Lab Goals
This lab was a review of python basics such as:
- Python Syntax
- Markdown
- Formatted Printing
- Loops
- Conditionals
- Functions
- Basic Plotting

# Python Syntax
Edited print statements and simple calculations to ensure proper syntax
```python
myage = 19

print (f"My age is {myage}")

# Markdown
Used Latex to type text in bold, italics, and both. As well, made bullet points and practiced writing equations
```python
F⃗ =ma⃗  

V2f=V2i+2ad 

Δx=v0t+(1/2)at2 

v=v0+at 

v2=v20+2aΔx

# Loops
Practiced with for and while loops
```python
list = []
for num in range(0,1000):
  list.append(num*13)
print(list)
len(list)

# Basic Plotting
Plotted three graphs based on our solution to a kinematics problem
```python
import matplotlib.pyplot as plt

t = np.linspace(0,5,100)
a = -9.81*np.ones(len(t))
v = 15
y = 50 + 15*t - 4.9*t**2
vf = v + a*t

plt.figure()

plt.subplot(3,1,1)
plt.plot(t, a)
plt.title("Acceleration vs.Time")
plt.xlabel("Time")
plt.ylabel("Acceleration")

plt.subplot(3,1,2)
plt.plot(t, vf)
plt.title("Velocity vs. Time")
plt.xlabel("Time")
plt.ylabel("Velocity")

plt.subplot(3,1,3)
plt.plot(t, y)
plt.title("Position vs. Time")
plt.xlabel("Time")
plt.ylabel("Position")


