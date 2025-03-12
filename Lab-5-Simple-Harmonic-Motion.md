# Lab Goals
In this lab we use the Euler method and the Euler-Cromer method to model Simple Harmonic Motion. As well, show how certain computational techniques may work better for certain types of systems such as Simple Harmonic Motion.

## Overview
In this Lab we used the Euler method and the Euler-Cromer method to model the motion of a simple harmonic oscillator and a pendulum. The Euler-Cromer method is a modified version of the Euler method that will allow us to model systems that conserve energy, a point that the Euler method fails. The Euler-Cromer method calculates velocity before position. Then, you use the velocity of the same step to calculate the position.

### Download Data to use for modeling
Download and Save data into arrays of time, position, and velocity.
```python
!pip install wget
import wget
!wget https://raw.githubusercontent.com/rfinn/computational_physics/refs/heads/main/data/shm_mass_spring_good.csv
# use astropy to read in your data file
from astropy.io import ascii
data = ascii.read("shm_mass_spring_good.csv",delimiter=',')
# save the time and position data
time = data['Time(s)']
position = data['Position(m)']
velocity = data['Velocity(m/s)']
# subtract the mean of the position from the position
mean_pos = np.mean(position)
position = position - mean_pos
```

### Plot  and Analyze Position vs. Time
Plotting the data with the analytic solution overlayed we can see what the graph should look like for position vs. time.
```python
# values of period and amplitude from the graph
A = 0.0425 # amplitude in m (farthest away from equilibrium)
T = 0.75 # period in sec (peak to peak)
# calculate omega
omega = 2*np.pi/T
print(omega)
# write a function to calculate the position of the SHO
# input = A, omega, phi, t
# return = position
def calculate_position(A,omega,phi,t_analytic):
  y = A*np.cos(omega*t_analytic - phi)
  return y
t_analytic = np.linspace(0,5,101)
phi = -np.pi/4
analytic_pos = calculate_position(A,omega,phi,t_analytic)
# enter your code to plot your data and analytic solution
# be sure to use your function
plt.figure()
plt.scatter(time,position)
plt.plot(time,analytic_pos)
plt.xlabel('Time(s)')
plt.ylabel('Position(m)')
plt.title("Position vs. Time")
```
![image](https://github.com/user-attachments/assets/58ddf634-5436-4621-967b-001e8d5311d9)

### Modeling with Euler Method
Using the Euler method, we can see that the graphs below do not match the solution for a mass on a spring. This is because the energy is not conserved in the system. Therefore, the Euler method does not conserve energy and cannot accurately model systems like simple harmonic motion.
```python
# acceleration function here
# write the multi-line comment at the beginning
def acceleration(k,m,x):
  """
  description:
calculates acceleration using Hooke's Law

  parameters:
spring constant, k
mass, m
displacemet from equilibrium, x

  return:
  acceleration, a
  """
  # your code here
  a = -k*x/m
  return a

# write your initialize function
# be sure to include your multi-line comment string

def initialize(x0,v0,tmax,dt):
  """
  description:
calculates number of steps given the total time and dt. Initializes x positiion
and velocity arrays
  parameters:
initial x position, x0
initial velocity, v0
tmax
dt
  return:
time, position, velocity

  """
  nsteps = int(tmax/dt)
  t = np.zeros(nsteps)
  x = np.zeros(nsteps)
  v = np.zeros(nsteps)
  x[0] = x0
  v[0] = v0
  return t,x,v

# define the values for the initial position and velocity
# use the values you determined from Part 1
x0 = 0.02933467673783252
vx0 = -0.3215557336807251

# set the amplitude, mass and spring constant to the values from Part 1
A = 0.0425
m = 150
k = m*omega**2

# Enter the period you determined from Part 1
T = 0.75
# set the time step to a small fraction of the period
dt = T/100

# set tmax to 5x the period
tmax = 5*T


# call initialize
t,x,v = initialize(x0,vx0,tmax,dt)


# call calculate
t,x,v = calculate(t,x,v,k,m,dt)

# plot position versus time
# set the figure size to (8,6)
plt.figure()
plt.plot(t,x,color ='b')
plt.xlabel('Time(s)')
plt.ylabel('Position(m)')
plt.title('Euler Position vs. Time')


# overplot your analytic solution from Part 1
plt.plot(time,analytic_pos,color = 'r')
plt.legend()
```
![image](https://github.com/user-attachments/assets/199f7aec-6b13-47ef-9f5d-9c2f9392df3e)
![image](https://github.com/user-attachments/assets/cde22643-1db9-4bb0-8b32-3d102034f548)


### Modeling with Euler-Cromer Method
We can modify the calculate statement to calculate the velocity at each step before position. We can then use these velocity values to calculate position. The graphs below are a much more accurate model of harmonic motion. As well, we can see the energy in the system is conserved.
```python
 your euler_cromer_calculate

def euler_cromer_calculate(t,x,v,k,m,dt):
  """
  description:
calculates the time, position, and velcoity, using v[1] rather than v[i-1]
  parameters:
time, t
position, x
velocity, v
spring constant, k
mass, m
time step, dt
  return:
  """
  for i in range(1,len(t)):
    t[i] = t[i-1] + dt
    v[i] = v[i-1] + acceleration(k,m,x[i-1])*dt
    x[i] = x[i-1] + v[i]*dt
  return t,x,v

# copy your main function cell from above
# call euler_cromer_calculate instead of calculate
# define the values for the initial position and velocity
# use the values you determined from Part 1
x0 = 0.02933467673783252
vx0 = -0.3215557336807251

# set the amplitude, mass and spring constant to the values from Part 1
A = 0.0425
m = .15
k = m*omega**2

# Enter the period you determined from Part 1
T = 0.75
# set the time step to a small fraction of the period
dt = T/100

# set tmax to 5x the period
tmax = 5*T


# call initialize
tcromer,xcromer,vcromer = initialize(x0,vx0,tmax,dt)


# call calculate
tcromer,xcromer,vcromer = euler_cromer_calculate(t,x,v,k,m,dt)

# plot position versus time
# set the figure size to (8,6)
plt.figure()
plt.plot(tcromer,xcromer,color ='b')
plt.xlabel('Time(s)')
plt.ylabel('Position(m)')
plt.title('Euler-Cromer Position vs. Time')


# overplot your analytic solution from Part 1
plt.plot(time,analytic_pos,color='r')
plt.legend()
```
![image](https://github.com/user-attachments/assets/1ad6fec5-e6d7-43b9-8202-97c1a823cb91)
![image](https://github.com/user-attachments/assets/ebe4e163-4e0e-4eb9-8049-fd39d6c73778)

### Position(Cromer) vs. Velocity(Cromer)
This graph shows how the motion of the oscillator returns back to its original and repeats periodically using the Euler-Method.
```python
plt.figure()
plt.scatter(xcromer, vcromer, c=tcromer)
plt.ylabel('Velocity(m/s)')
plt.xlabel('Position(m)')
plt.title('Position(cromer) vs. Velocity(cromer)')
# This graph shows the periodic nature of the velocity and position of the oscillatory motion.
# As the position increases the velocity decreses and vice versa.
```
![image](https://github.com/user-attachments/assets/6143b668-43d8-41f6-b643-ef71f11b263d)


### Damped Oscillator Euler-Cromer Method
We can modify the acceleration function from earlier to account for damping. We can then use this acceleration function in the calculate function.
```python
# acceleration function here
# write the multi-line comment at the beginning
def acceleration(omega, x, q=0, vx=0):
  """
  description:
calculates the accerlation the mass experiences
  parameters:
omega, angular freuency
x, position
q, damping constant
vx, velocity in x directon
  return:
acceleration

  """
  # your code here
  a = -omega**2*x - q*vx
  return a

# write your calculate function here
def calculate(t,x,v,omega,dt,q=0):
  """
  description:
calculates the final time, position, and velocity of the mass
  parameters:
t, time
x, position
v, velocity
omega, angular frequency
dt, step size
q, damping constant
  return:
time, position, velociy arrays
  """
  for i in range(1,len(t)):
    t[i] = t[i-1] + dt
    v[i] = v[i-1] + acceleration(omega, x[i-1], q=q, vx=v[i-1])*dt
    x[i] = x[i-1] + v[i]*dt
  return t,x,v
 # enter parameters from above
# set the amplitude, mass and spring constant to the values from Part 1
A = .05
m = 1
k = 1
x0 = A
vx0 = 0
phi = 0
# calculate omega from k and m
omega = np.sqrt(k/m)
# calculate the period from omega
T = 2*np.pi/omega
# set the time step to a small fraction of the period
dt = T/100

# set tmax to 3x the period
tmax = 3*T

# create figure and set the figure size to (10,4)
plt.figure(figsize=(10,4))

# adjust spacing between subplots
plt.subplots_adjust(wspace=.3)


# choose 3 different values of q to create the damping scenarios shown above
qvals = [0, 0.5, 2, 5]
for myq in qvals:
  # call initialize
  t,x,v = initialize(x0,vx0,tmax,dt)

  # call calculate
  t,x,v = calculate(t,x,v,omega,dt,q=myq)


  plt.subplot(1,2,1)
  # plot position versus time
  plt.plot(t,x,label=f'q={myq}')
  plt.xlabel('Time(s)')
  plt.ylabel('Position(m)')

  plt.subplot(1,2,2)
  # plot velocity vs position - the phase space diagram
  plt.plot(x,v,label=f'q={myq}')
  plt.ylabel('Velocity(m/s)')
  plt.xlabel('Position(m)')
plt.subplot(1,2,1)
# overplot your analytic solution from Part 1
t_analytic = np.linspace(0,tmax,1000)
xeqn = A*np.cos(omega*t_analytic)
plt.plot(t_analytic,xeqn,ls='--',lw=3,label='Analytic Solution')
plt.legend()
plt.title('SHO with Damping')
# label axes for subplot(1,2,1) using 16 point font

# add a title and legend for suplot(1,2,1)

plt.subplot(1,2,2)
# label axes for subplot(1,2,2) using 16 point font

# add a title (Phase Space Diagram) and legend for suplot(1,2,2)
plt.title('Phase Space Diagram')
plt.legend()
```
![image](https://github.com/user-attachments/assets/0f627cd5-a19f-4f59-bef9-8bc131596af8)

### Damped and Driven Oscillator Euler-Cromer
We can further modify the acceleration function to account for a driving force as well as damping. Then we can use this acceleration function in the calculate function.
```python
def acceleration(omega, x, q=0, vx=0,FD=0, Omega_D=0, t=0):
  """
  description:
calculates the accerlation the mass experiences
  parameters:
omega, angular freuency
x, position
q, damping constant
vx, velocity in x directon
  return:
acceleration

  """
  # your code here
  a = -omega**2*x - q*vx + FD*np.sin(Omega_D*t)
  return a

def calculate(t,x,v,omega,dt,q=0,FD=0,Omega_D=0):
  """
  description:
calculates the final time, position, and velocity of the mass
  parameters:
t, time
x, position
v, velocity
omega, angular frequency
dt, step size
q, damping constant
  return:
time, position, velociy arrays
  """
  for i in range(1,len(t)):
    t[i] = t[i-1] + dt
    v[i] = v[i-1] + acceleration(omega, x[i-1], q=q, vx=v[i-1],FD=FD,Omega_D=OmegaD,t=t[i-1])*dt
    x[i] = x[i-1] + v[i]*dt
  return t,x,v
```
![image](https://github.com/user-attachments/assets/fdd88f63-0f31-4940-b98d-c5ca4acf060e)

### Damped and Driven Pendulum
Another example of Simple Harmonic Motion is a pendulum. We can apply damping and a driving force to a pendulum as well and use the Euler Cromer method to model it.
```python
# your accelerationP function here
def accelerationP(omega,theta,q=0,vx=0,FD=0,Omega_D=0,t=0):
  a = -omega**2*np.sin(theta) - q*vx + FD*np.sin(Omega_D*t)
  return a

# your main code here

# parameters from above
theta0 = np.pi/6
omega0 = 0

# parameters of the pendulum
g = 9.8
l = 9.8
omega = np.sqrt(g/l)

# calculate period T from omega
T = 2*np.pi/omega

# set the time step to a small fraction of the period
dt = T/100

# set tmax to 10x the period
tmax = 10*T

# we will use a damping constant of 0.5 and explore the impact of
# different driving forces
myq = 0.5

# we set the frequency of the driving force to 2/3 of the natural frequency
OmegaD = 2/3*omega

###   PLOTTING
# make a figure with figsize=(10,4)
plt.figure(figsize=(10,4))
# adjust spacing between plots
plt.subplots_adjust(wspace=.3)


# calculate the result for the following damping forces
FDlist = [0, 0.5, 1.2]

# loop over values of FD
for FD in FDlist:
  # call initialize
  t,x,v = initialize(theta0,omega0,tmax,dt)
  # call calculateP
  t,x,v = calculateP(t,x,v,omega,dt,q=myq,FD=FD,Omega_D=OmegaD)

  # plot position versus time in plt.subplot(1,2,1)
  plt.subplot(1,2,1)
  plt.plot(t,x,label=f'FD={FD}')
  plt.xlabel('Time(s)')
  plt.ylabel('Position(m)')
  # plot velocity vs position in plt.subplot(1,2,2)
  plt.subplot(1,2,2)
  plt.plot(x,v,label=f'FD={FD}')
  plt.xlabel('Position(m)')
  plt.ylabel('Velocity(m/s)')

# overplot your analytic solution
plt.subplot(1,2,1)
t_analytic = np.linspace(0,tmax,1000)
xeqn = A*np.cos(omega*t_analytic)
plt.legend()
# label axes for subplot(1,2,1) using 16 point font
plt.title('Damped and Driven Pendulum')
# add a title and legend for suplot(1,2,1)

plt.subplot(1,2,2)
# label axes for subplot(1,2,2) using 16 point font
plt.legend()
# add a title (Phase Space Diagram) and legend for suplot(1,2,2)
plt.title('Phase Space Diagram')

# your calculateP function here
def calculateP(t,x,v,omega,dt,q=0,FD=0,Omega_D=0):
  for i in range(1,len(t)):
    t[i] = t[i-1] + dt
    v[i] = v[i-1] + accelerationP(omega,x[i-1],q=q,vx=v[i-1],FD=FD,Omega_D=Omega_D,t=t[i-1])*dt
    x[i] = x[i-1] + v[i]*dt
    if (x[i]>np.pi):
      x[i] = x[i] - 2*np.pi
    if (x[i]<-np.pi):
      x[i] = x[i] + 2*np.pi
  return t,x,v
```
![image](https://github.com/user-attachments/assets/7727b180-3659-47bb-a14c-04d6757f2502)

We can see from the graphs that the motion of a damped and driven pendulum is chaotic. As the damping constant increases the oscillator begins to lose the periodic shape of its motion and eventually is not periodic at all as seen in the graphs in part 1. As seen in the graph when FD = 0 the motion is mostly linear, when FD = 0.5 the motion looks mostly periodic, and when FD = 1.2 the graph shows chaotic motion.