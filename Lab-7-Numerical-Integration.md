# Lab Goals
In this lab we Numerical Integration to find the area under a curve for different physical situations. As well, we saw how the Monte Carlo Technique can be used to find the Area under a curve by plotting random points on a graph.

## Overview
In this lab we used the technique of Numerical Integration to find the area under a curve, specifically a half circle. Numerical Integration is the process of taking the area of small trapezoids under a curve and adding them together to get a total area. By creating a function that uses the formula for the area of a trapezoid, (y2-y1)*(x2-x1)/2, and then sums these areas, we can use this function for any curve. The second part of this lab utilizes the Monre-Carlo technique of integration. Using pythons build in random number function, we can plot random numbers on a graph. Then, we can input conditions that specify whether the point is above or below the curve. Multiplying the total area of the graph itself by the ratio of Points-under-curve/Total-Points we can find the area under the curve.

### Creating the Function
We can use the general formula for the area of a trapezoid (1/2)*(y2-y1)*(x2-x1) to estimate the area under the curve using small trapezoids that fit the curve. We can them sum these trapezoids to find the total area under the curve. Using a for loop, we can fit many trapezoids under the curve and sum them all in the function. Using the mathisclose function we can check how accurate this method is as well as the percent error.
```python
def trap(y,x):
  '''
  inputs: x, y arrays

  function calulctas area under curve using trapezoid method

  outputs: area
  '''
  Atotal = 0
  for i in range(1,len(x)):
    A = (1/2)*(y[i]+y[i-1])*(x[i]-x[i-1])
    Atotal = Atotal + A
  return Atotal
```

### Area under a Half Circle
TO find the area under a half circle we can use the x values of the function. However, the y values must be converted to find the "height" of the curve. Using a new function, mycircle, we can find the height of the curve and then plug these valued into the trapezoid function. Notice how the 
```python
def mycircle(x,r=2):
  '''
  inputs: x array, optional radius with default argument of 2

  function calculates the y value for x using the function y=sqrt(4-x^2)

  outputs: y
  '''
  y = (np.sqrt(r**2-x**2))
  return y

xvals = np.linspace(-2,2,100)
yvals = mycircle(xvals,r=2)
A = trap(yvals,xvals)
print(f'Area = {A}')
Area = 6.276436078403621

print(math.isclose(A,2*np.pi,abs_tol = 1e-2))
percenterror = ((A-2*np.pi)/2*np.pi)*100
print(f'Percent errror = {percenterror}')
True
Percent errror = -1.0601663769984864
```

### Increasing the Accuracy
In the previous example the x array has only 100 values. This means that 100 trapezoids were used and summed. BY increasing the number of x values this subsequently increases the number of trapezoids summed. This increases the accuracy of the area found.
```python
xvals1000 = np.linspace(-2,2,1000)
yvals1000 = mycircle(xvals1000,r=2)
A1000 = trap(yvals1000,xvals1000)
print(f'Area = {A1000}')
print(math.isclose(A1000,2*np.pi,abs_tol = 1e-2))
percenterror1000 = ((A1000-2*np.pi)/2*np.pi)*100
print(f'Percent error = {percenterror1000}')

#As the step size of x increases the accuracy of A increases
Area = 6.28297463809257
True
Percent error = -0.03309182280540579
```

### Area Under Gaussian Distribution
Using the trap function we can calculate the area of any curve, even complex ones. Using the same method as before we can take an x array and create a function that returns the y values or the "height" of the function we want to integrate. This new function will just be the function of a gaussian distribution as a function of y, y=(1/sqrt(2πσ))*e^(-1/2)*(x−x¯/σ)^2.
```python
def mygauss(x,mean,sigma):
  '''
  inputs: x array, mean , sigma

  function caluclated the value of the gaussian function for x

  outputs: gaussian y value
  '''
  y = 1/(np.sqrt(2*np.pi)*sigma)*np.exp((-1/2)*((x-mean)/sigma)**2)
  return y

sigma = 1
x = np.linspace(-sigma,sigma,1000)
mean = 0
y = mygauss(x,mean,sigma)
A = trap(y,x)
print(A)
A=0.6826893305001367

x2 = np.linspace(-2*sigma,2*sigma,1000)
y2 = mygauss(x2,mean,sigma)
A2  = trap(y2,x2)
print(A2)
A2=0.9544994475751292

x3 = np.linspace(-3*sigma,3*sigma,1000)
y3 = mygauss(x3,mean,sigma)
A3  = trap(y3,x3)
print(A3)
A3=0.9973001240039716
```

### Checking Accuracy
Using python's built in integration method we can check the accuracy of the trapezoid method.
```python
# import scipy.integrate.trapezoid
import scipy.integrate

# set up x and y arrays for the half circle
x = np.linspace(-2,2,100)
y = mycircle(x,r=2)
# call scipy.integrate.trapezoid to perform the integration
Area = scipy.integrate.trapezoid(y,x)
# print your result and the expected answer in a formatted print statement
print(f'The area using the built in integration method is {Area}')
The area using the built in integration method is 6.276436078403619

# import scipy.integrate.trapezoid

# set up x and y arrays for the gaussian
sigma = 1
xgauss = np.linspace(-sigma,sigma,1000)
mean = 0
ygauss = mygauss(xgauss,mean,sigma)
# call scipy.integrate.trapezoid to perform the integration between $-1\sigma \le x \le 1\sigma$.
Areagauss = scipy.integrate.trapezoid(ygauss,xgauss)
# print your result and the expected answer in a formatted print statement
print(f'The area using the built in integration method is {Areagauss}')
The area using the built in integration method is 0.6826893305001358
```

### Monte Carlo Technique
Using pythons random number function, we can set bounds for the numbers and create a function to plot these points on a graph with a curve overlayed. Then, we can set conditions to mark the points above and below the curve. By multiplying the area of the rectangular graph by Number-Points-Below/Total-Points we can get the area under the curve.
```python
# your monte carlo function here
def mcintegrate(x,y,npoints,visualize=False):
  '''
  inputs: x array, y array, number of random points, optional visualize argument

  function plots random points of x and y and color codes them based on if they
  are under or above the curve y=sqrt(4-x^2). Based on the ratio of total points
  to points under the curve, the area under the curve can be caclulated.

  outputs: area under the curve
  '''
  xmin = np.min(x)
  xmax = np.max(x)
  ymin = np.min(y)
  ymax = np.max(y)
  xpoints = np.random.uniform(low=xmin,high=xmax,size=npoints)
  ypoints = np.random.uniform(low=ymin,high=ymax,size=npoints)
  goodflag = (ypoints < mycircle(xpoints))
  Ngood = np.sum(ypoints < mycircle(xpoints))
  Ntotal = len(xpoints)
  Integral = (Ngood/Ntotal)*(xmax-xmin)*(ymax-ymin)
  if visualize:
    plt.figure()
    plt.plot(x,mycircle(x),'k',label='y=sqrt(4-x^2)')
    plt.plot(xpoints[goodflag],ypoints[goodflag],'bo',label='good')
    plt.plot(xpoints[~goodflag],ypoints[~goodflag],'ro',label='bad')
    plt.title(f'Area of the graph is {Integral}')
    plt.xlabel('x')
    plt.ylabel('y')
    plt.legend()
  return Integral

# your code to calculate the area of a half circle using monte carlo
x = np.linspace(-2,2,100)
y = np.linspace(0,2,100)
npoints=1000

#used n = 1000 so the curve is still visable in black. for higher n the points
#cover the line

mcintegrate(x,y,npoints,visualize=True)
```
![image](https://github.com/user-attachments/assets/8db00e47-9c03-45d7-a13e-ba9ba9d24ab9)

