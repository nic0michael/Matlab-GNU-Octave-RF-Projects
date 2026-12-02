# Simple Labs using Matlab or GNU Octave
## Our goal 
Is to use these tools to take our Antenna, AF Amplifier, RF Filter (Common mode choke) measurements and display in a suitable Graph (or Pollar Plot)

## Assumptions
1. You have installed the required software as per **[readme.md](https://github.com/nic0michael/Matlab-GNU-Octave-RF-Projects/blob/master/README.md)**
2. Detailed descrpitions for these Labs are provided in **[octave.md](https://github.com/nic0michael/Matlab-GNU-Octave-RF-Projects/blob/master/Octave.md)**
3. We will only use selected labs here more are provided in **[octave.md](https://github.com/nic0michael/Matlab-GNU-Octave-RF-Projects/blob/master/Octave.md)** \
The numbers will be for those labs

What you will do is make real measurements and replace the values with what you measure. 

## 2. Experiment 1 – Oscilloscope Waveform

### Objective
Display an electrical waveform using 50 voltage measurements, simulating the appearance of an oscilloscope.

**Paste this in the command window:**

```matlab
% Experiment 1 - Oscilloscope Waveform

time_us = [
    0 10 20 30 40 50 60 70 80 90 ...
    100 110 120 130 140 150 160 170 180 190 ...
    200 210 220 230 240 250 260 270 280 290 ...
    300 310 320 330 340 350 360 370 380 390 ...
    400 410 420 430 440 450 460 470 480 490
];

voltage = [
    0.000 0.125 0.249 0.368 0.482 0.588 0.685 0.771 0.844 0.905 ...
    0.951 0.982 0.998 0.998 0.982 0.951 0.905 0.844 0.771 0.685 ...
    0.588 0.482 0.368 0.249 0.125 0.000 -0.125 -0.249 -0.368 -0.482 ...
    -0.588 -0.685 -0.771 -0.844 -0.905 -0.951 -0.982 -0.998 -0.998 -0.982 ...
    -0.951 -0.905 -0.844 -0.771 -0.685 -0.588 -0.482 -0.368 -0.249 -0.125
];

figure;

plot(time_us, voltage, '-o', ...
     'LineWidth', 1.5, 'MarkerSize', 4);

grid on;

title('Oscilloscope Voltage Waveform');
xlabel('Time (microseconds)');
ylabel('Voltage (V)');

ylim([-1.2 1.2]);
xlim([0 490]);

set(gca, 'XTick', 0:50:500);
set(gca, 'YTick', -1.0:0.2:1.0);
```

### Result
![https://github.com/nic0michael/Matlab-GNU-Octave-RF-Projects/blob/master/pictures/Oscilloscope.png}(https://github.com/nic0michael/Matlab-GNU-Octave-RF-Projects/blob/master/pictures/Oscilloscope.png)

---


# 6. Experiment 4 – AF Amplifier Frequency Response

## Objective

Investigate the frequency response of an electronic amplifier by applying a variable-frequency input signal and measuring its output voltage.

The signal generator will sweep from 100 Hz to 100 kHz. The input voltage will remain constant while the output voltage is measured at each frequency.

GNU Octave will display the results as a frequency spectrum.

**Paste this in the command window:**

```matlab
% Experiment 4 - Amplifier Frequency Response

% Frequency measurements in Hz

frequency = [
    100 200 300 500 1000 2000 3000 ...
    5000 7000 10000 15000 20000 ...
    25000 30000 35000 40000 50000 ...
    60000 70000 85000 100000
];

% Measured amplifier output voltage in Volts RMS

output_voltage = [
    0.70 0.89 0.94 0.98 1.00 1.00 1.00 ...
    1.00 0.99 0.98 0.95 0.89 ...
    0.85 0.80 0.76 0.73 0.66 ...
    0.59 0.53 0.48 0.43
];

% Plot amplifier frequency response

figure;

semilogx(frequency, output_voltage, '-o', ...
    'LineWidth', 1.5, 'MarkerSize', 5);

grid on;

title('Amplifier Frequency Response');
xlabel('Frequency (Hz)');
ylabel('Output Voltage (V RMS)');

xlim([100 100000]);
ylim([0 1.2]);

% Display measurement points

set(gca, 'XTick', ...
    [100 1000 10000 100000]);

% Calculate voltage gain

input_voltage = 0.1;

gain = output_voltage / input_voltage;

% Calculate gain in dB

gain_dB = 20 * log10(gain);

% Display gain spectrum

figure;

semilogx(frequency, gain_dB, '-o', ...
    'LineWidth', 1.5, 'MarkerSize', 5);

grid on;

title('Amplifier Gain vs Frequency');
xlabel('Frequency (Hz)');
ylabel('Gain (dB)');

xlim([100 100000]);
```

### Result
!{}(https://github.com/nic0michael/Matlab-GNU-Octave-RF-Projects/blob/master/pictures/AF_Amplifier.png)
---

# **7. Experiment 5 – Yagi Antenna Azimuth Polar Pattern**

## **Objective**

Measure and display the horizontal radiation pattern of a Yagi antenna.

The antenna will be rotated horizontally through 360 degrees in steps of 15 degrees. At each position, measure the received field strength in dB.

GNU Octave will use these measurements to produce an azimuth polar plot showing the antenna's directional characteristics.

The following example contains 24 sample measurements. These are illustrative values representing a directional Yagi antenna. Replace them with your actual measurements.

The strongest measurement is normalised to 0 dB.

**Paste this in the command window:**

```matlab
% Experiment 6 - Yagi Antenna Azimuth Polar Pattern

% Measurement angles in degrees
azimuth_deg = [
    0 15 30 45 60 75 90 105 ...
    120 135 150 165 180 195 210 225 ...
    240 255 270 285 300 315 330 345
];

% Measured field strength relative to maximum (dB)
field_db = [
     0 -0.5 -1 -2 -4 -7 -12 -18 ...
    -25 -18 -12 -9 -8 -9 -12 -18 ...
    -25 -22 -18 -14 -10 -7 -4 -1
];

% Normalise maximum measurement to 0 dB
field_db = field_db - max(field_db);

% Convert dB values into positive plotting radii
% Display range: -30 dB to 0 dB
radius = field_db + 30;

% Convert azimuth to polar angles
% 0 degrees = top
% Angles increase clockwise

theta = (90 - azimuth_deg) * pi / 180;

% Close the polar pattern by repeating the first point
theta = [theta theta(1) - 2*pi];
radius = [radius radius(1)];

% Create polar plot
figure;

polar(theta, radius, '-o');

title('Yagi Antenna - Azimuth Radiation Pattern');

% Set radial scale
set(gca, 'ytick', [0 10 20 30]);
set(gca, 'yticklabel', ...
    {'-30 dB', '-20 dB', '-10 dB', '0 dB'});

grid on;
```
### Result
!{https://github.com/nic0michael/Matlab-GNU-Octave-RF-Projects/blob/master/pictures/Yagi.png}(https://github.com/nic0michael/Matlab-GNU-Octave-RF-Projects/blob/master/pictures/Yagi.png)
---


