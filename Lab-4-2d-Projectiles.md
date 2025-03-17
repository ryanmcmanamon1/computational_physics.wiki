# Lab Goals
In this Lab we used the Euler Method to model a projectile with and without air resistance. As well, investigate how launch angle can affect the motions of the projectile.

## Overview
In this Lab we modeled the motion of a cannon ball. We graphed position versus time to see how air resistance and the angle of launch affect the speed and range of the cannonball. We use the Euler Method to predict the speed and position of the cannonball by stepping forward in time by small amounts.



### Setting Variables
First, we must calculate the x and y components of the velocity of the cannonball using the launch angle and the coefficient of air resistance. As well, set up all initial variables and assign them.
```python
# enter the mass, radius of cannon ball
m = 4.5 # what is a good value for the mass of a cannon ball (kg)
r = 0.1016 #radius of cannon ball (m)

# enter acceleration
g = 9.81

# enter initial conditions
theta0_deg = 30 # degrees
v0 = 700. #m/s for a cannon ball
# convert angle to radians - numpy functions need angle in radians!
theta0 = np.radians(theta0_deg)
y0 = 100
x0 = 0

# calculate the initial x and y velocities
v0x = v0*np.cos(theta0)
v0y = v0*np.sin(theta0)

# enter time step dt
dt = 0.1

# calculate B2 here and save it as myB2
'''calculate drag coefficiant'''
C = 0.5
rho = 1.225
A = np.pi*r**2
myB2 = 1/2*C*rho*A
```

### Acceleration Functions
To calculate the range of the cannonball we must find acceleration in both the x and y directions. In these equations we account for air resistance.
```python
# write your function to calculate the vertical acceleration
def vertical_accel(myB2,m,v0y,v0):
  '''calculate vertical accelertion with drag accounting for g'''
  ay = -g - (myB2/m)*v0*v0y
  return ay

# write your function to calculate the horizontal acceleration
def horizontal_accel(myB2,m,v0x,v0):
  '''calculate horizontal acceleration with drag'''
  ax = (-myB2/m)*v0*v0x
  return ax
```

### Main Calculate Function
This function calculates the x position, y position, velocity in the x and y direction, and the time arrays. It sets the first value of these arrays to the initial variables set previously. This function uses a while loop to continue to calculate values until the y position value is 0, meaning the cannonball has hit the ground. As well, we must store the results with the correct variables.
```python
# write your calculate function to compute the Euler solution for position and velocity
# NOTE: this function will initialize the x/y position and velocities as empty lists
def calculate_euler(v0x,v0y,x0,y0,myB2,m):
  '''calculate t, x, y, vx, and vy values accounting for airresistance in x and y direction'''
  x = [x0]
  y = [y0]
  vx = [v0x]
  vy = [v0y]
  t = [0]
  i = 1
  while(y[i-1]>=0):
    x.append(x[i-1] + vx[i-1]*dt)
    y.append(y[i-1] + vy[i-1]*dt)
    v = np.sqrt(vx[i-1]**2 + vy[i-1]**2)
    vy.append(vy[i-1] + vertical_accel(myB2,m,vy[i-1],v)*dt)
    vx.append(vx[i-1] + horizontal_accel(myB2,m,vx[i-1],v)*dt)
    t.append(t[i-1]+dt)
    i = i + 1
  return t,x,y,vx,vy

# Call your function to run the calculation
t,x,y,vx,vy = calculate_euler(v0x,v0y,x0,y0,myB2,m)
```

### Plotting Results
Graph x vs. y position, time vs. y position, and time vs. x position. The final graph is a graph withy no air resistance. Observe how the range and motion pattern changes with the presence of air resistance.
```python
# plot your results
plt.figure()
plt.plot(x,y,'bs')
plt.xlabel('x position')
plt.ylabel('y position')
plt.title('Plot of x vs. y position')

plt.figure()
plt.plot(t,y,'bs')
plt.xlabel('time')
plt.ylabel('y position')
plt.title('Plot of time vs. y position')

plt.figure()
plt.plot(t,x,'bs')
plt.xlabel('time')
plt.ylabel('x position')
plt.title('Plot of time vs. x position')
```
![image](https://github.com/user-attachments/assets/cbba68a2-5a67-4657-885e-ae2248e88bbd)
![image](https://github.com/user-attachments/assets/91f969ab-352b-4b69-9273-6430677d78f7)
![image](https://github.com/user-attachments/assets/a468aba4-9cf6-40b8-93bf-be99b390c704)
![image](https://github.com/user-attachments/assets/d6b18723-9d8c-4757-a443-914691f8a78f)

### How launch angle affects motion
We can use a for loop to calculate and graph the motion of the projectile for varying angles of theta to see how the launch angle affects the motion. With air resistance the range increases as the angle increases to a certain point. Then, it decreases because the x component of the velocity begins to decrease as the angle increases. We can also use this model to show the effect of air resistance on the range of the projectile at different launch angles. 
```python
theta0_deg = np.arange(15,90,15)
theta0 = np.radians(theta0_deg)
v0x = v0*np.cos(theta0)
v0y = v0*np.sin(theta0)
x0 = 0
y0 = 100

plt.figure()
'''display the x vs. y graph for all degrees of theta'''
for i in theta0_deg:
  v0x = v0*np.cos(np.radians(i))
  v0y = v0*np.sin(np.radians(i))
  t,x,y,vx,vy = calculate_euler(v0x,v0y,x0,y0,myB2,m)
  plt.plot(x,y,label=f'{i} degrees')
  plt.xlabel('x position')
  plt.ylabel('y position')
  plt.title('Plot of x vs. y position for varying  degrees of theta')
  plt.legend()
```
![image](https://github.com/user-attachments/assets/91617d70-73af-48fc-9a53-041bf7f30d93)
![image](https://github.com/user-attachments/assets/eed14964-d964-4a32-af07-6bf30f04e7b9)

