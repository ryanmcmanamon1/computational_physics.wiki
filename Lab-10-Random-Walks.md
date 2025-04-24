# Lab Goals
This lab we developed an understanding of how random numbers can be used. Using random numbers, we scaled the python random number functions into random walks in 2 and 3 dimensions. Also, we investigated how this then can be scaled into Brownian motion. 

## Overview 
In this lab we investigated many ways that random numbers can be used. They can be used to represent simple systems like dice rolls to more complex ones like Brownian Motion. Random numbers can be scaled from just simple randomly drawn numbers into more complex systems like random walks in 1 and 2 dimensions and Brownian motion.

### Dice rolls
Random numbers can be used to represent a dice roll. In python the function np.random.randint() returns a random integer. By setting the maximum and minimum integer that we want returned, we can let the function only return an integer from 1 to 6, just as rolling dice does.
```python
def rolldie(rollnum):
  '''
  inputs: number of rolls

  function gives value from 1 to 7 simulating dice roll

  outputs: values of each dice roll
  '''
  num = np.random.randint(1,7,size=rollnum)
  return num

rollnums = [10,100,1000]

mybins=np.arange(1,10)
plt.figure(figsize=(12,4))
i=1
for rollnum in rollnums:
  plt.subplot(1,3,i)
  results = rolldie(rollnum)
  plt.title(f'{rollnum} rolls')
  plt.hist(results,mybins)
  i=i+1
```
![image](https://github.com/user-attachments/assets/9607a253-6cf2-45a1-87c8-05d8b34cd78b)

### Random Walks in 1 Dimension
Random numbers can also be used to represent a random walker. This walker can take a step on one unit length at a time, either left(negative) or right(positive). Using the function np.random.random() we can have a random number returned, not just an integer. If the random number is less than 0.5 the walker will move left, if it is greater, it will move right. Below is a graph of two random walkers.
```python
def randomwalker(Nsteps=100,stepsize=1):
  '''
  inputs: Number of steps, size of steps

  function chooses random number and moves walker forward or backward depending
  on the value

  outputs: position of the walker
  '''
  x = np.zeros(Nsteps)
  for i in range(1,Nsteps):
    randnum = np.random.random()
    if randnum < 0.5:
      x[i] = x[i-1] - stepsize
    else:
      x[i] = x[i-1] + stepsize
  return x

Nsteps = 100
walker1 = randomwalker(Nsteps=100)
walker2 = randomwalker(Nsteps=100)

plt.figure()
plt.plot(walker1,'bo',label='walker 1')
plt.plot(walker2,'ks',label='walker 2')
plt.title('2 random walkers')
plt.xlabel('Nsteps')
plt.ylabel('Position')
plt.legend()
```
![image](https://github.com/user-attachments/assets/ed6b27df-05b1-4323-aba3-af1fda5d7402)

### Mean Square Average in 1 Dimension
Below is the mean square average plot of 500 different walkers each taking 100 steps. Notice that the graph is linear. The mean square average of the position of the walker increases as the number of steps increases proportionally.
```python
Nwalkers = 500
Nsteps = 100

# create an array xsq_sum to store 100 values of the x^2
xsq_sum = np.zeros(Nsteps)
# create a loop to call your function 500 times (or Nwalkers times)
for n in range(Nwalkers):
  x = randomwalker(Nsteps=Nsteps)
# after each call, square the x values that are returned and add them to xsum
  xsq_sum += x**2

# once the loop is over, divide xsum by the number of walkers to get xsq_ave
xsq_ave = xsq_sum/Nwalkers

# create a plot of xsq_ave versus the number of steps.
plt.figure()
plt.plot(xsq_ave,'bo')
plt.xlabel('Nsteps')
plt.ylabel('Position Square Average')
plt.title('Nsteps vs. Position Square Average of 500 walkers')

steplenght = np.arange(Nsteps)
# fit a polynomial to your data
c = np.polyfit(steplenght,xsq_ave,1)
print(c)
# plot the best-fit polynomial with the data
yline = np.polyval(c,xsq_ave)
plt.plot(yline,'k')

# create a plot of xsq_ave versus the number of steps.
plt.figure()
plt.plot(xsq_ave,'bo')
plt.xlabel('Nsteps')
plt.ylabel('Position Square Average')
plt.title('Nsteps vs. Position Square Average of 500 walkers')

steplenght = np.arange(Nsteps)
# fit a polynomial to your data
c = np.polyfit(steplenght,xsq_ave,1)
print(c)
# plot the best-fit polynomial with the data
yline = np.polyval(c,xsq_ave)
plt.plot(yline,'k')
```
![image](https://github.com/user-attachments/assets/eee65277-3098-400a-b2bd-d029aa205969)

### Varying Step Size
The linear relationship as seen in the previous graph can be seen even in increasing step size. When the step size is increased to 2, 3, and 4 the graphs still show a linear relationship. Below are the plots of the mean square averages of 500 walkers with step sizes of 2, 3, and 4.
```python
Nsteps = 100
xsq_sum2 = np.zeros(Nsteps)
xsq_sum3 = np.zeros(Nsteps)
xsq_sum4 = np.zeros(Nsteps)

for n in range(Nwalkers):
  x = randomwalker(Nsteps=Nsteps,stepsize=2)
  xsq_sum2 += x**2

xsq_ave2 = xsq_sum2/Nwalkers

for n in range(Nwalkers):
  x = randomwalker(Nsteps=Nsteps,stepsize=2)
  xsq_sum3 += x**2

xsq_ave3 = xsq_sum3/Nwalkers

for n in range(Nwalkers):
  x = randomwalker(Nsteps=Nsteps,stepsize=2)
  xsq_sum4 += x**2

xsq_ave4 = xsq_sum4/Nwalkers

c2 = np.polyfit(np.arange(Nsteps),xsq_ave2,1)
print(c2)
c3 = np.polyfit(np.arange(Nsteps),xsq_ave3,1)
print(c3)
c4 = np.polyfit(np.arange(Nsteps),xsq_ave4,1)
print(c4)

plt.figure()
plt.plot(xsq_ave2,label='step = 2')
plt.plot(xsq_ave3,label='step = 3')
plt.plot(xsq_ave4,label='step = 4')
plt.xlabel('Nsteps')
plt.ylabel('Position Square Average')
plt.legend()
```
![image](https://github.com/user-attachments/assets/734d3110-69f6-421b-a9ca-7fe9daed5f1d)


### Random Walks in 2 dimensions
This model can be adjusted to let allow the walker in more than just left or right. By using the random number function and setting the bounds to be from 0 to 2pi, we get a direction for the walker to move in 2 dimensions rather than just left or right. We can then take the cosine of this angle to get hte x position and the sin of this angle to get the y position.
```python
def randomwalker2d(Nsteps=100,stepsize=1):
  '''
  inputs: Number of steps, step size

  function models random walks in 2 dimensions,
  gives a random angle value to allow for
  movment in direction of the angle

  outputs: position of the walker
  '''
  x2d = np.zeros(Nsteps)
  y2d = np.zeros(Nsteps)
  for i in range(1,Nsteps):
    randangle = np.random.randint(0,2*np.pi)
    x2d[i] = x2d[i-1]+stepsize*np.cos(randangle)
    y2d[i] = y2d[i-1]+stepsize*np.sin(randangle)
  return x2d, y2d

x2d,y2d = randomwalker2d()

plt.figure()
plt.plot(x2d,y2d)
plt.xlabel('Nsteps')
plt.ylabel('Position')
plt.legend()
```
![image](https://github.com/user-attachments/assets/f6c4bbec-5200-44df-94aa-515b1126eb16)

### r^2 in 2 Dimensions
The radius of the position squared of the walker can be used similarly to the mean square value in 1 dimension. The value of r^2 increases proportionally with the number of steps. The graph below is a graph of the number of steps vs. r^2.
```python
Nwalkers = 500
stepsize = 1
r2 = np.zeros(Nsteps)
for n in range(Nwalkers):
  x2d,y2d = randomwalker2d(Nsteps=Nsteps)
  r2 += x2d**2 +y2d**2


r2avg = r2/Nwalkers
plt.figure()
plt.plot(r2avg)
plt.xlabel('Nsteps')
plt.ylabel('r^2')
plt.title('r^2 vs.Nsteps')
```
![image](https://github.com/user-attachments/assets/cc8974fd-1c01-43a8-a7cc-85de6c4e487f)

### Brownian Motion
Using the same program from the 2-dimensional walk, we can limit the motion of the particle to be inside of a box. Using a for loop we can calculate the random walk of a particle. To keep the particle inside the box we can use a while loop to make sure that each position value calculated in within the confines of the box. If the position value passes through the while loop, then particle moves, if not a new position is drawn to make sure the particle does not leave the box.
```python
def brownian(Nsteps=100,stepsize=1,L=10):
  '''
  inputs; Number of steps, stepsize

  function models brownian motion using random walks in 2 dimensiosn
  but keeps the particle inside the box of lenght L

  outputs: x and y position of the particle
  '''
  xbrownian = np.zeros(Nsteps)
  ybrownian = np.zeros(Nsteps)
  xbrownian[0] = 5
  ybrownian[0] = 5
  for i in range(1,Nsteps):
    randangle = np.random.randint(0,2*np.pi)
    xnew = xbrownian[i-1]+stepsize*np.cos(randangle)
    ynew = ybrownian[i-1]+stepsize*np.sin(randangle)
    while (xnew<0) | (xnew>L) | (ynew<0) | (ynew>L):
      randangle = np.random.randint(0,2*np.pi)
      xnew = xbrownian[i-1]+stepsize*np.cos(randangle)
      ynew = ybrownian[i-1]+stepsize*np.sin(randangle)
    xbrownian[i] = xnew
    ybrownian[i] = ynew
  return xbrownian, ybrownian

xbrownian,ybrownian = brownian()
plt.figure()
plt.plot(xbrownian,ybrownian)
```
![image](https://github.com/user-attachments/assets/28088c3c-b441-46a5-b8bd-c908750aca22)


### Animating Brownian Motion
The code below can be used to animate Brownian Motion using the function just created.
```python
nsteps = 10
print(f"Our animation will have {nsteps} timesteps")
L = 10 # length of the box that the particle is in


# call your random walker function to get the
# x and y positions
# pass in the length of the box L and the number of steps nsteps
xrand, yrand = brownian(Nsteps=Nsteps,L=L)

fig = plt.figure()
# set the range of our axes to the size of the box
ax = plt.axes(xlim=(0, L), ylim=(0,L))


# We also need to create an empty point that we'll draw into each frame
# This looks weird but it's just a regular plot...with no data in it!
point, = ax.plot([], [], 'ro', markersize=20)

# We need an initialization function that empties the point at the start
# of the animation
#
# These initialization routines are fairly common in other programs and
# routines.
#
# Note that all this is doing is emptying out the data!
def init():
    point.set_data([], [])
    return point,

# Now we need an animate function that takes in the step number
# and sets the values for the points
def animate(i):
    xpos = [xrand[i]]
    ypos = [yrand[i]]
    point.set_data(xpos, ypos)
    return point,

# Note that the number of frames is the number of steps here, though it doesn't have to be
# interval is the time in milliseconds between frames
# blit is whether or not to *only* draw the new stuff, see what happens when it's False
anim_walker = FuncAnimation(fig, animate, init_func=init,
                               frames=nsteps, interval=100, blit=True)

# We need this so it doesn't draw an extra figure
plt.close()

rc('animation', html='jshtml')
anim_walker
```