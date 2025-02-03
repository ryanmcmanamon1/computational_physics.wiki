# Lab Goals
The goal of this lab was to practice with different plot types and data visualization functions such as plotting, best fit lines, and standard deviation.

## Overview
In this lab we practiced using different plot types and data visulation functions

### Pulling Data from files
Practiced pulling data from a files
```python
!wget http://www-personal.umich.edu/~mejn/cp/data/stars.txt

star_data = np.loadtxt('stars.txt')
temp = star_data[:,0]
mag = star_data[:,1]
```

### Subplots
Practiced creating multiple plots on same plot
```python
theta = np.linspace(0,2*np.pi,200)
r = np.sin(theta)

fig, ax = plt.subplots(subplot_kw={'projection': 'polar'},figsize=(6,6))

ax.plot(theta, r)

theta = np.linspace(0,2*np.pi,200)
r = np.cos(theta)

ax.plot(theta, r)

ax.set_rticks([0.25, .5, .75,1])  # Less radial ticks
ax.grid(True)
```
![image](https://github.com/user-attachments/assets/87a66367-c240-4e4e-b456-0de5d19446e0)

```python
plt.subplot(2,2,1)
theta = np.linspace(0,2*np.pi,100)
plt.plot(theta,np.sin(theta))

plt.subplot(2,2,2)
plt.plot(theta,np.cos(theta))

plt.subplot(2,2,3)
plt.plot(theta,np.tan(theta))

plt.subplot(2,2,4)
plt.plot(theta,np.sin(theta))
plt.plot(theta,np.cos(theta))
plt.plot(theta,np.tan(theta))
```
![image](https://github.com/user-attachments/assets/88df9d0d-13ec-4a22-9c51-41598a710983)

### Scatter plots
Practiced different types of plots such as scatter plots
```python
plt.scatter(temp,mag,c=temp)
plt.xlabel('Temperature')
plt.ylabel('Magnitude')
```
![image](https://github.com/user-attachments/assets/67af0227-3d30-4aa7-afa6-34e243d82cb2)

### Image Uploading
Practiced uploading and displaying images
```python
from google.colab import files
uploaded = files.upload()

myimage = image.imread('Screenshot (49).png')
plt.imshow(myimage)

![image](https://github.com/user-attachments/assets/8481ecd9-4b37-4472-bb49-f7a572dc4e70)

### Histogram Mean and Standard Deviation
Practiced data visualization function such as best fit lines, standard deviation, slope, intercept, and mean
```python
plt.plot(frequency, voltage, 'bo')
plt.xlabel('Frequency')
plt.ylabel('Voltage')
plt.title('Milikan Data')
c = np.polyfit(frequency,voltage,1)
xline = np.linspace(min(frequency),max(frequency),100)
yline = np.polyval(c,xline)

plt.plot(xline,yline)

print("h= ",c[0]*1.6e-19)
print("work= ",c[1])
```
![image](https://github.com/user-attachments/assets/4a76f75d-0b85-4dbb-9691-032922a5735e)


```python
plt.axvline(np.mean(gauss_values),color = 'r')
plt.axvline(np.mean(gauss_values) - np.std(gauss_values), color = 'g')
plt.axvline(np.mean(gauss_values) + np.std(gauss_values), color = 'g')
```
![image](https://github.com/user-attachments/assets/d7d32776-ca6a-4429-a5e8-a1c586415c59)

### 3d Plots
```python
fig = plt.figure()
ax = plt.axes(projection = '3d')
time = np.linspace(0,10)
x = np.cos(time)
y = np.sin(time)
plt.plot(x,y,time)
plt.title('Spiral Motion')
```
![image](https://github.com/user-attachments/assets/da236427-e32e-499a-90b6-e823acf81072)


### Extra Practice with plot of choice
```python
distance = [1,2,3,4,5]
time = [5,10,15,20,25]
plt.bar(distance, time)
plt.xlabel('Distance')
plt.ylabel('Time')
```
![image](https://github.com/user-attachments/assets/d11d0517-7626-42cb-9a59-832bfc1a3098)


