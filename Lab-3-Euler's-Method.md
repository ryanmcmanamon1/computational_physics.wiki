# Lab Goals
In this Lab we used Euler's Method to model a system's change overtime.

## Overview
In this Lab we applied Euler's Method to model half-lives of Uranium atoms. Because we can find the rate of change of the nuclei, we can predict how many nuclei will be present in the future.

### Background
* Ordinary Differential Equation - equation that has only the first derivative of a function.
* Taylor Expansion - Method of describing function using polynomials, derivatives, and factorial. Useful to analyze and simplify complex function around a certain point.
* General Form of Euler Method - N(t + dt) = N(t) - N(t)/tau * dt. This form is useful because it can be used to predict the future values of a function as time(t) moves forward. We can use this in the lab to predict the number of nuclei in the future.


#### Creating the Initialize and Calculate Function
The initialize function takes the initial number of nuclei(N0), the rate of change(tau), the final time (tmax), and the change in time(dt) and calculated the time steps. Also, it ensures the first value for the number of nuclei becomes the intial value N0. As well, it makes the time array and number of nuclei array the same lenghts.



The calculate function takes the the rate of change(tau), the number of nuclei(n_nuclei), the time(t), and the change in time(dt) and gives back the number of nuclei(n_nuclei) and the time it takes to get to this value(t).
```python
# write function initialize here
def initialize(N0,tau,tmax,dt):
  '''create nsteps as integer'''
  nsteps = int(tmax/dt)
  '''make t and n_nucleai same length making them zeros at first'''
  t = np.zeros(nsteps)
  n_nuclei = np.zeros(nsteps)
  '''make first value of n_nuclei = N0'''
  n_nuclei[0] = N0
  return t, n_nuclei

# write your calculate function here
def calculate(t,n_nuclei,dt,tau):
  '''loop over data and return t and n_nuclei'''
  for i in range(1,len(t)):
    n_nuclei[i] = n_nuclei[i-1] - n_nuclei[i-1]/tau * dt
    t[i] = t[i-1] + dt
  return t,n_nuclei 
```

#### Plotting with Analytic Solution
Given initial values we van plot the solution giving us a curve to visualize the number of nuclei as time progresses. As well, we can solve this equation analytically and plot the function without initialize or calculate but just using the General Form equation.
```python
 plot the number of nuclei versus time using black squares
plt.plot(t,n_nuclei,"bs")

# plot the analytic solution using a solid black line
tanalytic = np.linspace(0,5,100)
plt.plot(tanalytic,N0*np.exp(-tanalytic/tau),"k")

plt.xlabel("Time")
plt.ylabel("Number Of Nuclei")
plt.legend(["dt=0.05","analytic"])
plt.title("Number of Nuclei")
```
![image](https://github.com/user-attachments/assets/dc25aa1b-f2e1-4c16-82e3-bb2aa9ee2327)

#### Effects of Time steps
Depending on how many steps we use, by changing dt, we get varying degrees of accuracy. The more steps you choose, a smaller dt, the more accurate your solution will be.
![image](https://github.com/user-attachments/assets/981e85ff-c3ee-4688-be3e-7133dd9d751a)

##### Other examples of the Euler Method
Another examples of the Euler method can be seen in modeling the speed of a cyclist. We can show how air resistance will affect the change in speed of the cyclist by using different calculate function, one that accounts for air resistant and one that doesn't. We can plot both on the same figure to see the change in speed. 
```python 
def initialize(v0,tmax,dt):
  nsteps = int(tmax/dt)
  v = np.zeros(nsteps)
  t = np.zeros(nsteps)
  v[0]=v0
  return t , v

def acceleration(P,m,v):
  a = P/(m*v)
  return a

def accel_resist(P,m,v,B2):
  ares = P/(m*v) - (B2/m)*v**2
  return ares

def calculate(t,v,dt,P,m):
  for i in range(1,len(t)):
    v[i] = v[i-1] + acceleration(P,m,v[i-1]) * dt
    t[i] = t[i-1] + dt
  return t , v

def calculate_resist(t,v,dt,P,m,B2):
  for i in range(1,len(t)):
    v[i] = v[i-1] + accel_resist(P,m,v[i-1],B2) * dt
    t[i] = t[i-1] + dt
  return t,v

P = 400
m = 70
v0 = 4
dt = 0.1
tmax = 200
rho = 1.225
C = 0.5
A = 0.33

B2 = (1/2*C*rho*A)

tnoair,vnoair = initialize(v0,tmax,dt)
tnoair,vnoair = calculate(tnoair,vnoair,dt,P,m)

tair,vair = initialize(v0,tmax,dt)
tair,vair = calculate_resist(tair,vair,dt,P,m,B2)

plt.figure(figsize = (6,6))
plt.plot(tnoair,vnoair,label="No Air Resistance")
plt.plot(tair,vair,ls='--',label="Air Resistance")
plt.xlabel('Time (sec)')
plt.ylabel('Velocity (m/s)')
plt.legend()
plt.title('Cyclist with air resistance')
```
![image](https://github.com/user-attachments/assets/b9fd156f-eb0e-48ce-851b-2856e6430d24)


