# Lab Goals
In this lab we used Fourier transformations to analyze Seismic Waves from earthquakes. Specifically, the 1985 Mexico City earthquake. The soil amplified the effects of the earthquake and certain buildings in Mexico City were affected more than others.

## Overview
During an earthquake seismic waves are emitted due to the shift of tectonic plates. These waves travel at certain frequencies and can by analyzed like any other wave. Due to the erratic nature of the waves, Fourier transformations can help analyze the fundamental frequencies at which the seismic waves travel at. We can them compare the frequency to the natural frequency of buildings of certain stories high. When these frequencies match increased effects of the seismic wave can be seen.

### Earthquake Distribution around the world
Using longitude and latitude data on the locations of earthquakes around the world from 1984 to 1986, we can see where earthquakes concentrate. Notice how in the graph the data naturally can show where tectonic plates meet due to the concentration on earthquakes in these locations.
```python
!wget  https://facultyweb.siena.edu/~rfinn/teaching/phys250/earthquakes-1984-1986.csv

from astropy.table import Table
equakes = Table.read('earthquakes-1984-1986.csv')

latitude = equakes['latitude']
longitude = equakes['longitude']
mag = equakes['mag']
plt.figure()
plt.scatter(longitude,latitude,sizes=mag)
plt.ylabel('Latitude')
plt.xlabel('Longitude')
plt.title('Earthquake Dsitribution')
```
![image](https://github.com/user-attachments/assets/17a32898-2015-4c22-9d24-708c1b2db0ef)


### Distribution of Magnitude of Earthquakes
To demonstrate the rarity of the magnitude of the Mexico City earthquake, below is a histogram of the magnitude of earthquakes from 1984 to 1986. The magnitude of the Mexico City earthquake was an 8.1. Notice in the graph below how little earthquakes reach this magnitude. Utilizing a print statement as seen below, calculating the fraction of earthquakes above a magnitude of 8 to the total magnitude it yields a result of, "the fraction of mag < 2.5 to those that have a magnitude of 8 is 0.0001016002032004064"
```python
mybins = np.arange(2,9,0.5)
plt.figure()
plt.hist(mag,bins=mybins)
plt.yscale('log')
mask = (mag >= 2.5)
total = len(mag[mask])
mask2 = (mag==8)
mag8 = mag[mask2]
fraction = len(mag8)/total
print(f'the fraction of mag < 2.5 to those that have a magnitude of 8 is {fraction}')
```
![image](https://github.com/user-attachments/assets/4cf5f3c2-06fc-4c3c-baf8-b73ec07ec4aa)

### Analyzing Seismic Waves
Taking data of the seismic waves from the 1985 Mexico City earthquake, we can plot the displacement, velocity, and acceleration data. Then, analyze with Fourier transformations of displacement, acceleration, and displacement to see what frequencies these waves are composed of. Below a zoomed in graph of the Fourier transformation is included to better see the peak in frequency.
```python
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/mex1985_waveform.csv

sgraph = Table.read('mex1985_waveform.csv')
print(sgraph)

a = sgraph['accel']
v = sgraph['vel']
disp = sgraph['displ']
t = sgraph['time']
plt.figure(figsize=(8,8))
plt.subplots_adjust(hspace=0.4)
plt.subplot(3,1,1)
plt.title('Mexico City Earthquake Data')
plt.plot(t,a)
plt.xlabel('time')
plt.ylabel('acceleration')
plt.subplot(3,1,2)
plt.plot(t,v)
plt.xlabel('time')
plt.ylabel('velocity')
plt.subplot(3,1,3)
plt.plot(t,disp)
plt.xlabel('time')
plt.ylabel('displacement')
```
![image](https://github.com/user-attachments/assets/92de5fc3-ef9b-4a5e-ab9d-0d159a3dd45c)
```python
fftA = np.fft.rfft(a)
fftV = np.fft.rfft(v)
fftDisp = np.fft.rfft(disp)
aspectrum = np.abs(fftA)
vspectrum = np.abs(fftV)
dispspectrum = np.abs(fftDisp)

N = len(t)
dt = t[1]-t[0]
freq = np.fft.rfftfreq(N, d=dt)
fnyquist = fmax/2
plt.figure()
plt.plot(freq,aspectrum)
plt.xlabel('frequencies')
plt.ylabel('accel spectrum')
plt.figure()
plt.plot(freq,vspectrum)
plt.xlabel('frequncies')
plt.ylabel('velocity spectrum')
plt.figure()
plt.plot(freq,dispspectrum)
plt.xlabel('frequencies')
plt.ylabel('displacement spectrum')
```
![image](https://github.com/user-attachments/assets/3c2b58f1-030c-4c99-a982-d537eb601fd3)

![image](https://github.com/user-attachments/assets/ee4a7f7d-c042-48d2-9739-9664ca23a98d)

![image](https://github.com/user-attachments/assets/80f83f24-dd55-432c-b5f9-226823458d47)
```python
plt.figure(figsize=(8,8))
plt.subplot(3,1,1)
plt.subplots_adjust(hspace=0.4)
plt.plot(freq,aspectrum)
plt.xlim(0.3,0.6)
plt.xlabel('frequency')
plt.ylabel('accel spectrum')
plt.subplot(3,1,2)
plt.plot(freq,vspectrum)
plt.xlim(0.3,0.6)
plt.xlabel('frequency')
plt.ylabel('velocity spectrum')
plt.subplot(3,1,3)
plt.plot(freq,dispspectrum)
plt.xlim(0.3,0.6)
plt.xlabel('frequency')
plt.ylabel('displacement spectrum')
```
![image](https://github.com/user-attachments/assets/c66ecd06-7c0a-425b-9c91-964ea92337c7)

### Determining the height of effected building
Using the graphs seen in the previous section, the peak ranges from 0.47 Hz to 055 Hz. We can use the equation below to relate the frequency to the number of stories. The number of stories that will resonate with this frequency is approximately 18 to 21 stories.

f=10/Nstories 

or

T=0.1*Nstories

