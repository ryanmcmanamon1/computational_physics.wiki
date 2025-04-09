# Lab 8 Goals
In this Lab we explore the process of Fourier Transforms. A Fourier Transform is a mathematical process that can help us to breakdown a complex wavefunction into the summation of simple sine and cosine functions. 

## Overview
To do the Fourier Transforms in this lab we used the built-in python Fourier transform functions, np.fft.rfft to convert input data into amplitudes, np.fft.rfftfreq to calculate frequencies arrays that correlate to amplitude, and np.fft.irfft to convert frequencies back into time data. The frequency data must be the absolute value of the Fourier transform to ensure we only consider the real components of the frequencies and not the imaginary components. By analyzing frequency vs. amplitude graphs we can see spikes that correlate to the components that the complex wave us made of. 


### Summing Sine and Cosine Waves
BY summing simple sine and cosine waves we can see the effect that the resultant wave has. It becomes more chaotic and random, making it difficult to see what components it is made of graphically. In this example only cosine functions are used that differ in amplitude and phase.
```python
# use linspace to set up time array called t
t = np.linspace(0,4,100)
# set up the three cosine curves
y1 = 0.5*np.cos(np.pi*t+ np.pi/2)
y2 = np.cos(2*np.pi*t + np.pi)
y3 = 0.75*np.cos(4*np.pi*t + 3*np.pi/2)
y4 = y1 + y2 + y3

plt.figure()
plt.plot(t,y1,label='0.5cos(pi*t+ pi/2)')
plt.plot(t,y2,label="np.cos(2pi*t + pi)")
plt.plot(t,y3,label='0.75np.cos(4pi*t + 3*pi/2)')
plt.plot(t,y4,label='sum')
plt.legend()
plt.xlabel('t')
plt.ylabel('y')
plt.title('Summing Cosine Functions')
```
![image](https://github.com/user-attachments/assets/bfa55fda-13c8-4dbf-b7fe-2d4331d14197)

### Fourier Transform of Summer Wave
Taking the summed wave created previously, we can compute the Fourier transform of this to show its components. Notice on the graph below how the spikes on the frequency vs. amplitude graph correlate to the components summed previously.
```python
# take the FFT of the summed wave by passing sumwave into np.fft.rfft
# save the output into the variable Y

Y = np.fft.rfft(y4)

# set power equal to the absolute value of Y
power = np.abs(Y) # the power

# set n equal to the length of the time array
n=len(t)

# calculate the time step between data points
dt = t[1]-t[0]

# use rfftfreq to get the array of frequencies
freq = np.fft.rfftfreq(n, d = dt)


# create a figure showing power versus frequency
# label the axes
# add a grid using plt.grid()
plt.figure()
plt.grid()
plt.plot(freq,power)
plt.xlabel('frequency')
plt.ylabel('power')
plt.title('Forier Transform')
```
![image](https://github.com/user-attachments/assets/ad1f4e17-ab43-4ea1-9ff8-ffef24efa715)


### Inverse Fourier Transform
Using the inverse Fourier transform function in python, we can take the frequency data and go back to time data. The graph below is a plot of the original function and the inverse Fourier transform to show that they have the same outputs.
```python
# feed Y into irfft and set the result equal to Yinv
Yinv = np.fft.irfft(Y)

# create a plot that shows Yinv vs t
plt.figure()
plt.plot(t,Yinv,label='inverse fourier transform')
plt.xlabel('time')
plt.ylabel('inverse frequency')
plt.title('Inverse Fourier Transform')
# overplot sumwave vs t using a dashed line
plt.plot(t,y4,'--',label='summed wave',color='k')
plt.legend()
```
![image](https://github.com/user-attachments/assets/465e6c41-b430-4c05-9291-30163a28ddd7)


### Analyzing Sunspots
We can use the Fourier transform to help analyze data that may seem complex at first. For example, below is a graph of the number of sunspots per month since January 1749. We can use q Fourier transforms to find the period of this data. This can provide insight on the pattern of sunspots found and how it behaves over time.
```python
!wget http://www-personal.umich.edu/~mejn/cp/data/sunspots.txt

month, nspots = np.loadtxt('sunspots.txt',unpack=True)
# make your graph here
plt.figure()
plt.plot(month,nspots)
plt.xlabel('month')
plt.ylabel('nspots')
plt.title('Month vs. Number of Spots')
```
![image](https://github.com/user-attachments/assets/24b8f4f3-b20d-40cc-b062-c36286ed9e4f)

```python
# run np.fft.rfft on nspots
Y = np.fft.rfft(nspots)

# set power equal to the absolute value of Y
power = np.abs(Y) # the power

# set n equal to the length of the time array
n=len(t)

# calculate the time step between data points
dt = t[1]-t[0]

# use rfftfreq to get the array of frequencies
freq = np.fft.rfftfreq(n, d = dt)

# run np.fft.rfft on nspots
Y = np.fft.rfft(nspots)
# copy code from part 2 to convert the output of np.fft.rfft to power
power = np.abs(Y)
n=len(month)
dt=month[1]-month[0]
# calculate the corresponding frequencies using np.fft.rfftfreq
freq = np.fft.rfftfreq(n, d = dt)

# calculate the period corresponding to each frequency
period = 1/freq/12

# plot the power versus period, rather than versus frequency
plt.figure()
plt.plot(period,power)
plt.ylabel('power')
plt.xlabel('period (years)')
plt.title('Power vs. Period')
plt.xlim(0,20)
plt.grid()
```
![image](https://github.com/user-attachments/assets/91f50288-537a-4d22-9f08-16197c7b88e3)


### Square Waves
Complex waves can be represented as the sum of sine and cosine function as shown before. This plot below shows the power of these summations and demonstrated how complex these summations can get, making analyzing their original components very difficult. Below if a graph of a square wave made from the summation of sine functions.
```python
T = 1# Period is 1 sec
a0 = 1 # no DC offset
w0 = 2*np.pi/T

# try adding 50 sine functions together
# let the frequency increase each time, and
# let the amplitude decrease as the frequency increases
sum=0
for i in range(1,100,2):
  # compute a new sine function
  y = np.sin(i*t*w0)/i
  sum += np.sin(i*t*w0)/i
  # plot the sine versus time
  plt.plot(t,y)
  # add the new function to the sum
plt.xlabel('time')
plt.ylabel('amplitude')
plt.title('Square Wave by adding Sine Waves ')
# plot the sumwave vs time
plt.plot(t,sum,color='k')
```
![image](https://github.com/user-attachments/assets/8befe7c8-931f-404a-9eb8-9d847e0d5f73)


### Analyzing Musical Instruments 
The sound of musical instruments can be understood as a wave function. By taking the fourier tranform of these function we can see the what frequency has a peak. This peak represents the note that the instruments are playing. In the graphs below it can be seen that the peak is at approximately 525 Hz making the note a C5.
```python
# wget files
!wget http://www-personal.umich.edu/~mejn/cp/data/piano.txt
!wget http://www-personal.umich.edu/~mejn/cp/data/trumpet.txt

# load files
piano = np.loadtxt('piano.txt',unpack=True)
trumpet = np.loadtxt('trumpet.txt',unpack=True)

# plot the waveforms
tnew=np.linspace(0,len(trumpet),len(piano))
plt.figure()
plt.plot(piano,label='piano')
plt.xlabel('time')
plt.ylabel('frequency')
plt.title('Piano')
plt.figure()
plt.plot(trumpet,label='trumpet')
plt.xlabel('time')
plt.ylabel('frequency')
plt.title('Trumpet')
```
![image](https://github.com/user-attachments/assets/3725f0c6-660f-4d68-b010-2bb71b36b64b)

![image](https://github.com/user-attachments/assets/f3b4ae3b-0bc6-4a7c-b489-9fda2f6968ef)

```python
# compute the Fourier transform of the piano data using rfft
# save the results as Ypiano
Ypiano = np.fft.rfft(piano)
# set Ppiano to the absolute value of Ypiano
Ppiano = np.abs(Ypiano)
# compute the Fourier transform of the trumpet data using rfft
# save the results as Ytrumpet
Ytrumpet = np.fft.rfft(trumpet)

# set Ptrumpet to the absolute value of Ytrumpet
Ptrumpet = np.abs(Ytrumpet)

# calculate the time array
timearr = np.arange(len(piano))/44100
n=len(timearr)
# calculate dt
dt = timearr[1] - timearr[0]
# convert the output from rfft to a frequency spectrum
freq = np.fft.rfftfreq(n, d = dt)
# plot power vs frequency for piano
plt.figure()
plt.plot(freq,Ppiano)
plt.grid()
plt.xlabel('frequency')
plt.ylabel('power')
plt.title('Piano Fourier Transform')
plt.xlim(500,600)
# plot power vs frequency for trumpet
plt.figure()
plt.plot(freq,Ptrumpet)
plt.grid()
plt.xlabel('frequency')
plt.ylabel('power')
plt.title('Trumpet Fourier Transform')
plt.xlim(500,600)
```
![image](https://github.com/user-attachments/assets/32477a95-37e1-4f33-804e-76a584e61456)
![image](https://github.com/user-attachments/assets/fb077443-e202-4057-a278-59905805198c)

### Discrete Fourier Transform
Rather than using the built in Fourier transform, a function can be created to manually take the Fourier transform. However, this function takes much more time to compute that the built-in function. The plots below show the discrete Fourier transform of a summed wave over plotted with the Fourier transform using the python built-in Fourier transform. Notice it gives the same values as the python Fourier transform.
```python
# your function here
def dft(y):
  """
  PARAMETERS
  y: array giving amplitude at evenly spaced time intervals

  RETURN
  c: fourier coefficients

  """
  # you can copy code from the slides
  from cmath import exp,pi
  N = len(y)
  c = np.zeros(N//2+1,complex)
  for n in range (N//2+1):
    for m in range(N):
      c[n] += y[m]*exp(-2j*pi*m*n/N)
  return c

# rebuild sum of 3 cosine waves here
om = np.array([np.pi,2*np.pi,4*np.pi])
Twave = 2*np.pi/om
print(Twave)
amp = [0.5,1,0.75]
phi = [np.pi/2,np.pi,3*np.pi/2]
phi = np.zeros(len(om))
t = np.linspace(0,4,100)
plt.figure()
sumwave = np.zeros(len(t))
for i,o in enumerate(om):
  y = amp[i]*np.cos(om[i]*t+phi[i])
  sumwave += y
  plt.plot(t,y,label=f"cos wave {i}")
plt.plot(t,sumwave,lw='3',color='k',ls='-',label='Sum',alpha=0.5)
plt.legend()
```
![image](https://github.com/user-attachments/assets/0bb98f3e-0b2a-4f79-bf9a-375889f99a9f)

```python
Ydft = dft(sumwave)

Yrfft = np.fft.rfft(sumwave)

n=len(t)
dt= (t[1]-t[0])
freq = np.fft.rfftfreq(n,d=dt)

plt.figure()
plt.plot(freq,np.abs(Ydft),'bo',markersize=4,label='DFT')
plt.plot(freq,np.abs(Yrfft),'co',markersize=12,mfc='none',label='RFFT')
plt.xlabel('frequency')
plt.ylabel('power')
plt.title('DFT vs. RFFT')
plt.legend()
```
![image](https://github.com/user-attachments/assets/3fb3a85c-75a1-4e15-9a74-ebf8a326641e)


### Inverse Fourier Transform Continued
Below is a graph of the inverse Fourier transform using the discrete Fourier transform, then using the python inverse Fourier transform to go back to time data. Over plotted is the original function. Notice they give the same values, proving that the discrete Fourier transform produces the correct data.
```python
# your code here
ynew = np.fft.rfft(sumwave)
yinv = np.fft.irfft(ynew)

# your plot here
plt.figure()
plt.plot(sumwave)
plt.plot(yinv,'ko')
plt.xlabel('Time (sec)')
plt.ylabel('Amplitude')
plt.title('Inverse Fourier Transform')
```
![image](https://github.com/user-attachments/assets/90e6b0c2-4478-4b19-9038-f00e76f781af)

### Filtering Noice from a Signal
Fourier Transforms also can be used to show the effect of noise filtration. By taking the Fourier transform then only keeping the frequencies that meet certain criteria, we can filter out the undesired frequencies and keep only the ones wanted. Then, we can take the inverse Fourier transform of this frequency array to have a wave with only the desired frequencies and no noise. Below is the code for t a function filtered_noise that uses Fourier transforms to filter. The plots show the difference from before and after filtration.
```python
t = np.linspace(0,4,1000)
w=2*np.pi
wave = np.sin(w*t)
wave2 = np.cos(w*10*t)/10
wave3 = np.cos(w*15*t)/15
wave4 = wave + wave2 + wave3



# plot the input signal
plt.figure()
plt.plot(t,wave4)
plt.xlabel('time')
plt.ylabel('amplitude')
```
![image](https://github.com/user-attachments/assets/ee5c54da-237c-4c2c-ab42-7b5b6d5585ed)

```python
def filter_noise(t,y,fmax=10):
  # take the fft
  Y = np.fft.rfft(y)
  # filter noise - any frequencies above fmax
  n=len(t)
  dt = t[1]-t[0]
  freq = np.fft.rfftfreq(n,d=dt)
  flag = freq >fmax
  Yfiltered = Y.copy()
  Yfiltered[flag] = 0
  # take the ifft of the filtered wave
  yfiltered = np.fft.irfft(Yfiltered)
  plt.figure()
  plt.plot(freq,Y,'bo')
  plt.plot(freq,Yfiltered,'rs',mfc='None')
  # return results
  return yfiltered

yfiltered = filter_noise(t,wave4,fmax=9)
plt.figure()
plt.plot(t,wave4,label='original')
plt.plot(t,yfiltered,label='filtered')
plt.xlabel('time')
plt.ylabel('amplitude')
plt.title('Filterd vs. Orignal Signal')
plt.legend()
```
![image](https://github.com/user-attachments/assets/8b3eb87c-1a0c-49de-b046-5c05888d53a7)


### Musical Instruments Continued
The same process can be done for all instruments that emit a sound wave. Below are some more examples. 
```python
# compare all 4 audio files in one figure with 4 rows and 1 column
samplerate, signalviolin = wavfile.read('violin-C4.wav')
N = len(signalviolin)
T = 1/samplerate
t = N/samplerate # length of recording
t_array_violin = np.arange(0,t,T)
plt.figure(figsize=(8,8))
plt.subplots_adjust(hspace=0.8)
plt.subplot(4,1,1)
plt.plot(t_array_violin,signalviolin)
plt.xlabel("time (sec)")
plt.ylabel("amplitude")
plt.title('Violin')

samplerate, signalflute = wavfile.read('flute-C4.wav')
N = len(signalflute)
T = 1/samplerate
t = N/samplerate # length of recording
t_array_flute = np.arange(0,t,T)
plt.subplot(4,1,2)
plt.plot(t_array_flute,signalflute)
plt.xlabel("time (sec)")
plt.ylabel("amplitude")
plt.title('Flute')

samplerate, signalpiano = wavfile.read('piano-C4.wav')
N = len(signalpiano)
T = 1/samplerate
t = N/samplerate # length of recording
t_array_piano = np.arange(0,t,T)
plt.subplot(4,1,3)
plt.plot(t_array_piano,signalpiano)
plt.xlabel("time (sec)")
plt.ylabel("amplitude")
plt.title('Piano')

samplerate, signaltrumpet = wavfile.read('trumpet-C4 (2).wav')
N = len(signaltrumpet)
T = 1/samplerate
t = N/samplerate # length of recording
t_array_trumpet = np.arange(0,t,T)
plt.subplot(4,1,4)
plt.plot(t_array_trumpet,signaltrumpet)
plt.xlabel("time (sec)")
plt.ylabel("amplitude")
plt.title('Trumpet')
```
![image](https://github.com/user-attachments/assets/88da8511-9fe2-4f97-bf5e-caf5b64df4ba)
```python
# plot the output from fft (plot power versus frequency) for all 4 instruments
Yviolin = np.fft.rfft(signalviolin)
Yflute = np.fft.rfft(signalflute)
Ypiano = np.fft.rfft(signalpiano)
Ytrumpet = np.fft.rfft(signaltrumpet)

n_violin=len(signalviolin)
dt_violin = t_array_violin[1]-t_array_violin[0]
frequency_violin = np.fft.rfftfreq(n_violin,d=dt_violin)

n_flute=len(signalflute)
dt_flute = t_array_flute[1]-t_array_flute[0]
frequency_flute = np.fft.rfftfreq(n_flute,d=dt_flute)

n_piano=len(signalpiano)
dt_piano = t_array_piano[1]-t_array_piano[0]
frequency_piano = np.fft.rfftfreq(n_piano,d=dt_piano)

n_trumpet=len(signaltrumpet)
dt_trumpet = t_array_trumpet[1]-t_array_trumpet[0]
frequency_trumpet = np.fft.rfftfreq(n_trumpet,d=dt_trumpet)


plt.figure(figsize=(8,8))
plt.subplots_adjust(hspace=0.8)
plt.subplot(4,1,1)
plt.plot(frequency_violin[:N//2+1],np.abs(Yviolin[:N//2+1]))
plt.xlabel('Time (sec)')
plt.ylabel('Amplitude')
plt.title('Violin')
plt.subplot(4,1,2)
plt.plot(frequency_flute[:N//2+1],np.abs(Yflute[:N//2+1]))
plt.xlabel('Time (sec)')
plt.ylabel('Amplitude')
plt.title('Flute')
plt.subplot(4,1,3)
plt.plot(frequency_piano[:N//2+1],np.abs(Ypiano[:N//2+1]))
plt.xlabel('Time (sec)')
plt.ylabel('Amplitude')
plt.title('Piano')
plt.subplot(4,1,4)
plt.plot(frequency_trumpet[:N//2+1],np.abs(Ytrumpet[:N//2+1]))
plt.xlabel('Time (sec)')
plt.ylabel('Amplitude')
plt.title('Trumpet')
```
![image](https://github.com/user-attachments/assets/2fde6808-a239-499f-a4d4-37f6780d7fb7)

### Adding Noise to a Signal
To add noise to a signal, random values can be added throughout the signal. This can be seen on the Fourier transform as the random peaks in the frequency. This will alter the sound and add background noise to the note being played.
```python
Ypianonew = np.fft.rfft(signalpiano)
Ypianonoise = Ypianonew.copy()
plt.plot(np.abs(Ypianonew),'bo')
Ypianonoise[10000] = np.random.random()*1e6
Ypianonoise[12000] = np.random.random()*1e6
Ypianonoise[14000] = np.random.random()*1e6

Ypianoinv = np.fft.irfft(Ypianonoise)
plt.plot(Ypianonoise)
Audio(data=Ypianoinv, rate=samplerate)
```
![image](https://github.com/user-attachments/assets/7fe3ddf1-a095-4718-9cf4-fc99958ddddb)


