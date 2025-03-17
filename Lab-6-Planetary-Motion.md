# Lab Goals
In this lab we used the Euler-Cromer method model Planetary Motion. Specifically, the Earth's orbit around the sun, Mercury's orbit around the sun, and Earth's orbit around the sun factoring the force of gravity dur to Jupiter as well.


## Overview
In this Lab we investigated the motion of planers around the sun. By fixing the sun at the center, we can adapt the code to model any plant that orbits the sun by changing the input variables. We also modeled the motion of Earth around the sun also factoring in the force of gravity due to Jupiter and saw how varying masses of Jupiter can change Earth's orbit. This is another example of how the Euler-Cromer method is more accurate than the Euler method when modeling systems that conserve energy, like planetary motion.

### General Code for Planetary Motion
Using the Euler-Cromer method we can use the code below to model the motion of any planet around the sun. The distance must be calculated at each step to correctly calculate the motion. A distance function can be input into the calculate function and included into the loop.
```python
# write your initialize function here
def initialize(x0,y0,v0x,v0y,tmax,dt):
  '''
  input: x0,y0,v0x,v0y,tmax,dt

  Function creates and initializes arrays. Also calcuated nsteps

  Output: tarr,xarr,yarr,vxarr,vyarr
  '''
  nsteps = int(tmax/dt)
  xarr = np.zeros(nsteps)
  yarr = np.zeros(nsteps)
  vxarr = np.zeros(nsteps)
  vyarr = np.zeros(nsteps)
  tarr = np.zeros(nsteps)
  xarr[0] = x0
  yarr[0] = y0
  vxarr[0] = v0x
  vyarr[0] = v0y
  return tarr, xarr, yarr, vxarr, vyarr

# write your distance function here
def distance(x,y):
  '''
  input: x,y

  function calculated hypontenus of traingle with lenghts x and y

  output: r
  '''
  r = np.sqrt(x**2 + y**2)
  return r

# write your calculate function
def calculate(tarr,xarr,yarr,vxarr,vyarr,dt,cromer=True):
'''
input: tarr,xarr,yarr,vxarr,vyarr,dt,optional cromer input

Function calculates time, position, and velocities. Allows to use either euler or cromer method.
Calculated radial distance for each time step.

output: tarr,xarr,yarr,vxarr,vyarr
'''
  for i in range(1,len(tarr)):
    r = distance(xarr[i-1],yarr[i-1])
    tarr[i] = tarr[i-1] + dt
    vxarr[i] = vxarr[i-1] + -(4*np.pi**2*xarr[i-1])/r**3*dt
    vyarr[i] = vyarr[i-1] + -(4*np.pi**2*yarr[i-1])/r**3*dt
    if cromer:
      xarr[i] = xarr[i-1] + vxarr[i]*dt
      yarr[i] = yarr[i-1] + vyarr[i]*dt
    else:
      if i<2:
        print('using Euler')
      xarr[i] = xarr[i-1] + vxarr[i-1]*dt
      yarr[i] = yarr[i-1] + vyarr[i-1]*dt
  return tarr, xarr, yarr, vxarr, vyarr

# write your make_plots function here
def make_plots(tarr,xarr,yarr,vxarr,vyarr):
'''
input: tarr,xarr,yarr,vxarr,vyarr

Function created three plots. Plots x position vs. y position as scatter with color label on 1st plot.
Plots x,y, and radial position vs. time on second plot. And plots x velocity, y velocity, total veloc vs. time on third plot.

output: no returns
'''
  plt.figure(figsize=(15,4))
  plt.subplots_adjust(wspace=.35)
  plt.subplot(1,3,1)
  plt.plot(xarr,yarr)
  plt.xlabel('x position')
  plt.ylabel('y position')
  plt.scatter(xarr,yarr,c=tarr,s=10)
  plt.colorbar(label="time (yr)")
  plt.axis('equal')
  plt.plot(0,0,'yo',mec='k',markersize=16)
  plt.subplot(1,3,2)
  plt.plot(tarr,xarr,label='x')
  plt.plot(tarr,yarr,label='y')
  plt.xlabel('time')
  plt.ylabel('position')
  plt.plot(tarr,np.sqrt(xarr**2 + yarr**2),label='r')
  plt.legend()
  plt.subplot(1,3,3)
  plt.plot(tarr,vxarr,label='x velocity')
  plt.plot(tarr,vyarr,label='y velocity')
  plt.xlabel('time')
  plt.ylabel('position')
  plt.plot(tarr,np.sqrt(vxarr**2 + vyarr**2),label='total velocity')
  plt.legend()

# write your main function here
def main(x0,y0,v0x,v0y,tmax,dt,cromer=True):
  '''
input: x0,y0,v0x,v0y,tmax,dt, optional cromer input

function calls initialie, calculate, and make_plot and stores values.

output: no returns
'''
  tarr, xarr, yarr, vxarr, vyarr = initialize(x0,y0,v0x,v0y,tmax,dt)
  tarr, xarr, yarr, vxarr, vyarr = calculate(tarr,xarr,yarr,vxarr,vyarr,dt,cromer=cromer)
  make_plots(tarr,xarr,yarr,vxarr,vyarr)
  return tarr, xarr, yarr, vxarr, vyarr
```

### Eath's Orbit/Stability of the Results
The graphs below are models of the Earth's orbit around the sun. As well, a model of Earth's motion after increasing the period to ensure the accuracy of the model after multiple revolutions around the sun.
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 1 # time in years
dt = 0.01 # time step in years


# call main
tarr, xarr, yarr, vxarr, vyarr = main(x0,y0,v0x,v0y,tmax,dt,cromer=True)
```
![image](https://github.com/user-attachments/assets/986c4d5f-6315-4a4a-8239-547f7540a2ed)
![image](https://github.com/user-attachments/assets/7a21bf13-f01c-49d0-8721-3f4067ad0077)

### Modifying the Initial Velocities
By modifying the initial velocity's, we can test's the accuracy of our models to ensure they follow the laws of planetary motion. Keplar's 1st Law states that the planets orbit the Sun in elliptical orbits, with the Sun at one of the foci. In the models we see that as the initial velocity is increased by 1 the motion becomes more elliptical and the sun is at the foci of the eclipse. Keplar's 2nd Law states that planets sweep out equal area in equal time. This means that planets travel faster when they are closer to the Sun, and slower when they are further from the Sun. In the models we see that the Earth moves fastest when closest to the sun and slowest when farthest away from the sun. These results show the models are accurate.
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y =  2*np.pi + 1 # initial y velocity in AU/yr
tmax = 2 # time in years
dt = 0.01 # time step in years


# call main
tarr, xarr, yarr, vxarr, vyarr = main(x0,y0,v0x,v0y,tmax,dt,cromer=True)
```
![image](https://github.com/user-attachments/assets/a93ce152-4b1c-47b7-9ef4-61b747492e52)

```python
# write code to decrease initial velocity by one
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi - 1 # initial y velocity in AU/yr
tmax = 2 # time in years
dt = 0.01 # time step in years


# call main
tarr, xarr, yarr, vxarr, vyarr = main(x0,y0,v0x,v0y,tmax,dt,cromer=True)
```
![image](https://github.com/user-attachments/assets/ff023071-1ea9-4a04-af70-4b7dece924b0)

### Euler vs. Euler-Cromer Method
As in all oscillatory motion, energy is conversed throughout the system. Planetary motion is no different, the energy is conserved. This means tnat the Euler method would not be accurate in modeling planetary motion, as the planet would fall out of orbit and drift away. The graphs below show the Euler Method example of planetary motion.
![image](https://github.com/user-attachments/assets/e0b201f4-28d1-4bcb-b4f8-99108148ddfa)

### Adapting Code for other Planets
We can use the same code for any planet that orbits the sun just by adjusting the initial conditions. Below is the motion of Mercury around the sun.
```python
GMs = 4*np.pi**2
Ms = 2E33
Mp = 2.4E23
a = 0.39
e = 0.206
r = a*(1+e)
vmin = np.sqrt(GMs)*np.sqrt(((1-e)/r)*1+(Mp/Ms))
x0 = r # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = vmin # initial y velocity in AU/yr
tmax = 1 # time in years
dt = 0.01# time step in years

tarr, xarr, yarr, vxarr, vyarr = main(x0,y0,v0x,v0y,tmax,dt,cromer=True)
```
![image](https://github.com/user-attachments/assets/aeda33e3-f342-4124-b28a-939876132259)

### Earth's Orbit with Jupiter's Gravitational Force
To model Earth's orbit to include the gravitational force of Jupiter, we have to adjust the code to include this as well. We must add the position and velocity of Jupiter in the x and y directions as variables in the initialize function. Then, the distance from Jupiter to the Sun must be calculated and Earth to Jupiter. Finally, we can adjust the plot function to plot Jupiter's variables on the same graph as Earth's. Below are the motion of Earth and Jupiter around the sun with varying masses of Jupiter, 1x the mass, 10x the mass, and 1000x the mass.
```python
def initialize_jupiter(x0,y0,xj0,yj0,v0x,v0y,vj0x,vj0y,tmax,dt):
  '''
  input: x0,y0,v0x,v0y,tmax,dt

  Function creates and initializes arrays. Also calcuated nsteps

  Output: tarr,xarr,yarr,vxarr,vyarr
  '''
  nsteps = int(tmax/dt)
  xarr = np.zeros(nsteps)
  yarr = np.zeros(nsteps)
  xjarr = np.zeros(nsteps)
  yjarr = np.zeros(nsteps)
  vxarr = np.zeros(nsteps)
  vyarr = np.zeros(nsteps)
  vjxarr = np.zeros(nsteps)
  vjyarr = np.zeros(nsteps)
  tarr = np.zeros(nsteps)
  xarr[0] = x0
  yarr[0] = y0
  xjarr[0] = xj0
  yjarr[0] = yj0
  vjxarr[0] = vj0x
  vjyarr[0] = vj0y
  vxarr[0] = v0x
  vyarr[0] = v0y
  return tarr, xarr, yarr, xjarr, yjarr, vxarr, vyarr, vjxarr, vjyarr


def calculate_jupiter(tarr,xarr,yarr,xjarr,yjarr,vxarr,vyarr,vjxarr,vjyarr,dt,ME,MS,MJ):
  '''
input: tarr,xarr,yarr,vxarr,vyarr,dt,optional cromer input

Function calculates time, position, and velocities. Allows to use either euler or cromer method.
Calculated radial distance for each time step.

output: tarr,xarr,yarr,vxarr,vyarr
  '''
  print(MJ)
  for i in range(1,len(tarr)):
    r = distance(xarr[i-1],yarr[i-1])
    rj = distance(xjarr[i-1],yjarr[i-1])
    rEJ = np.sqrt((xarr[i-1]-xjarr[i-1])**2 + (yarr[i-1]-yjarr[i-1])**2)
    tarr[i] = tarr[i-1] + dt
    vxarr[i] = vxarr[i-1] + -4*np.pi**2*xarr[i-1]/r**3*dt - 4*np.pi**2*(MJ/MS)*(xarr[i-1]-xjarr[i-1])/rEJ**3*dt
    vyarr[i] = vyarr[i-1] + -4*np.pi**2*yarr[i-1]/r**3*dt - 4*np.pi**2*(MJ/MS)*(yarr[i-1]-yjarr[i-1])/rEJ**3*dt
    vjxarr[i] = vjxarr[i-1] + -4*np.pi**2*xjarr[i-1]/rj**3*dt - 4*np.pi**2*(ME/MS)*(xjarr[i-1]-xarr[i-1])/rEJ**3*dt
    vjyarr[i] = vjyarr[i-1] + -4*np.pi**2*yjarr[i-1]/rj**3*dt - 4*np.pi**2*(ME/MS)*(yjarr[i-1]-yarr[i-1])/rEJ**3*dt
    xarr[i] = xarr[i-1] + vxarr[i]*dt
    yarr[i] = yarr[i-1] + vyarr[i]*dt
    xjarr[i] = xjarr[i-1] + vjxarr[i]*dt
    yjarr[i] = yjarr[i-1] + vjyarr[i]*dt
  return tarr, xarr, yarr, xjarr, yjarr, vxarr, vyarr, vjxarr, vjyarr

def make_plots_jupiter(tarr,xarr,yarr,xjarr,yjarr,vxarr,vyarr,vjxarr,vjyarr):
  '''
input: tarr,xarr,yarr,vxarr,vyarr

Function created three plots. Plots x position vs. y position as scatter with color label on 1st plot.
Plots x,y, and radial position vs. time on second plot. And plots x velocity, y velocity, total velo vs. time on third plot.

output: no returns
  '''
  plt.figure(figsize=(15,4))
  plt.subplots_adjust(wspace=.35)
  plt.subplot(1,3,1)
  plt.plot(xarr,yarr,label='earth')
  plt.xlabel('x position')
  plt.ylabel('y position')
  plt.scatter(xarr,yarr,c=tarr,s=10)
  plt.colorbar(label="time (yr)")
  plt.axis('equal')
  plt.plot(0,0,'yo',mec='k',markersize=16)
  plt.plot(xjarr,yjarr,label='jupiter')
  plt.scatter(xjarr,yjarr,c=tarr,s=10)
  plt.axis('equal')
  plt.subplot(1,3,2)
  plt.plot(tarr,xarr,label='x earth')
  plt.plot(tarr,yarr,label='y earth')
  plt.plot(tarr,xjarr,label='x jupiter')
  plt.plot(tarr,yjarr,label='y jupiter')
  plt.xlabel('time')
  plt.ylabel('position')
  plt.plot(tarr,np.sqrt(xarr**2 + yarr**2),label='r')
  plt.legend()
  plt.subplot(1,3,3)
  plt.plot(tarr,vxarr,label='earth x velocity')
  plt.plot(tarr,vyarr,label='earth y velocity')
  plt.plot(tarr,vjxarr,label='jupiter x velocity')
  plt.plot(tarr,vjyarr,label='jupiter y velocity')
  plt.xlabel('time')
  plt.ylabel('position')
  plt.plot(tarr,np.sqrt(vxarr**2 + vyarr**2),label='total velocity')
  plt.legend()
```
![image](https://github.com/user-attachments/assets/c3a22cef-01aa-4660-a768-dbb03b02ef29)
```python
ME = 6E24
MS = 2E30
MJ = (1.9E27)*10
eJ = 0.048
radiusJ = 5.20
x0 = 1
y0 = 0
xj0 = 5.2
yj0 = 0
v0x = 0
v0y = 2*np.pi/1
vj0x = 0
vj0y = 2*np.pi*radiusJ/11.8
tmax = 12
dt = 0.01

tarr, xarr, yarr, xjarr, yjarr, vxarr, vyarr, vjxarr, vjyarr = main_jupiter(x0,y0,xj0,yj0,v0x,v0y,vj0x,vj0y,tmax,dt,ME,MS,MJ)
```
![image](https://github.com/user-attachments/assets/9bf2d716-1562-4965-ae53-44f50b115a8e)
```python
ME = 6E24
MS = 2E30
MJ = (1.9E27)*1000
eJ = 0.048
radiusJ = 5.20
x0 = 1
y0 = 0
xj0 = 5.2
yj0 = 0
v0x = 0
v0y = 2*np.pi/1
vj0x = 0
vj0y = 2*np.pi*radiusJ/11.8
tmax = 4
dt = 0.01

tarr, xarr, yarr, xjarr, yjarr, vxarr, vyarr, vjxarr, vjyarr = main_jupiter(x0,y0,xj0,yj0,v0x,v0y,vj0x,vj0y,tmax,dt,ME,MS,MJ)
```
![image](https://github.com/user-attachments/assets/5f85ac18-0532-423d-978a-b0fdf8783fcc)


