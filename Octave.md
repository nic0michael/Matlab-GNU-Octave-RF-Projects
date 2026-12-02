# GNU Octave
To help solve Engineering Problems
Compatable to the Matlab Language
works with matrixcees, solve numerical problems
visualize mathematical problems
Process computational data 
support complex computational workflows
The goal was to remove obstacles
This became a general purpose scientific system

## Download GNU Octave
https://octave.org/
https://octave.org/download
### Linux
https://wiki.octave.org/Octave_for_GNU/Linux#Distribution_independent
For Mint Linux its available as a package and a Flatpack
### Docker
docker pull docker.io/gnuoctave/octave:11.3.0

---

# Instructions for Using GNU Octave

GNU Octave is a free, open-source numerical computing environment. It allows you to enter commands, create arrays, perform calculations and display graphs.

This laboratory notebook uses GNU Octave to analyse electronic signals and measurements.

## 1. Starting GNU Octave

1. Download and install GNU Octave from https://octave.org.
2. Start GNU Octave.
3. Locate the **Command Window** in the GNU Octave interface.
4. You can enter commands directly into the Command Window and press Enter to execute them.

## 2. Entering Your First Commands

Let's start with a simple example.

Enter the following commands into the Command Window:

```matlab
voltage = [1.0 1.5 2.0 1.5 1.0]
```

GNU Octave creates an array containing five voltage measurements.

You should see the following result:

```text
voltage =

   1.0000   1.5000   2.0000   1.5000   1.0000
```

## 3. Creating an Array

An array is a collection of values stored under one variable name.

For example, we can create an array containing time measurements and another containing voltage measurements.

```matlab
time_ms = [0 10 20 30 40];

voltage = [1.0 1.5 2.0 1.5 1.0];
```

Each voltage measurement corresponds to a time measurement at the same array position.

## 4. Displaying a Graph

GNU Octave can plot the values stored in arrays.

Enter the following command:

```matlab
plot(time_ms, voltage, '-o');

grid on;

xlabel('Time (ms)');
ylabel('Voltage (V)');

title('My First Voltage Graph');
```

A new graph window will open displaying the five voltage measurements.

## 5. Running the Laboratory Experiments

The experiments in this notebook provide complete GNU Octave programs.

To run an experiment:

1. Open the GNU Octave editor.
2. Create a new file.
3. Copy the complete experiment program into the editor.
4. Save the file using a `.m` extension, for example `experiment1.m`.
5. Press the Run button in the editor.
6. View the resulting graph in the graphics window.

You can also execute individual commands directly in the Command Window.

**Tip:** You can modify the voltage arrays to enter your own electronic measurements and rerun the experiments to see the results.

---

---

 
## Electronic Laboratory Notebook

**Purpose:** Practical experiments in electronic signal measurement, waveform analysis and frequency-domain analysis using GNU Octave.

**Software:** GNU Octave

**Sampling interval:** 10 microseconds (µs)  
**Number of samples:** 50  
**Sampling frequency:** 100 kHz

---

# 1. Introduction

GNU Octave is an open-source numerical computing environment that can be used to perform electronic measurements and signal analysis.

In this laboratory notebook, we use sample voltage measurements to simulate an oscilloscope and perform Fast Fourier Transform (FFT) analysis.

We will investigate:

1. Displaying an electrical waveform.
2. Introducing harmonic distortion (15% THD).
3. Analysing a waveform using FFT and displaying its frequency spectrum.

All experiments use voltage arrays containing 50 measurements taken at 10 µs intervals.

# 2. Experiment 1 – Oscilloscope Waveform

## Objective

Display an electrical waveform using 50 voltage measurements, simulating the appearance of an oscilloscope.

## Experimental parameters

| Parameter | Value |
|---|---:|
| Number of samples | 50 |
| Sampling interval | 10 µs |
| Sampling frequency | 100 kHz |
| Waveform frequency | 2 kHz |
| Peak voltage | 1 V |
| Minimum voltage | -1 V |
| Peak-to-peak voltage | 2 V |

## GNU Octave program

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

## Expected observations

- The display shows a sinusoidal waveform.
- The voltage varies between +1 V and -1 V.
- The peak-to-peak voltage is 2 V.
- Each measurement is separated by 10 µs.
- The fundamental frequency is 2 kHz.

## Record your observations

Describe the waveform and its appearance.

---

# 3. Experiment 2 – Harmonic Distortion (15% THD)

## Objective

Introduce harmonic distortion into the original waveform and observe how the signal changes.

A real-world electrical signal is rarely a perfect sine wave. Electronic components, amplifiers and other devices can introduce harmonic distortion.

For this experiment, the waveform contains:

- Fundamental frequency: 2 kHz.
- Third harmonic: 6 kHz.
- Fifth harmonic: 10 kHz.
- Total Harmonic Distortion: approximately 15%.

The voltage array is pre-calculated. No waveform-generation formula is required.

## Experimental parameters

| Parameter | Value |
|---|---:|
| Fundamental frequency | 2 kHz |
| Peak-to-peak voltage | 2 V |
| Third harmonic | 10% |
| Fifth harmonic | 11.18% |
| Total harmonic distortion | Approximately 15% |

## GNU Octave program

```matlab
% Experiment 2 - Distorted Oscilloscope Waveform
% Approximately 15% THD

time_us = [
    0 10 20 30 40 50 60 70 80 90 ...
    100 110 120 130 140 150 160 170 180 190 ...
    200 210 220 230 240 250 260 270 280 290 ...
    300 310 320 330 340 350 360 370 380 390 ...
    400 410 420 430 440 450 460 470 480 490
];

voltage = [
    0.000 0.226 0.421 0.561 0.643 0.679 0.692 0.708 0.746 0.809 ...
    0.887 0.958 1.000 1.000 0.958 0.887 0.809 0.746 0.708 0.692 ...
    0.679 0.643 0.561 0.421 0.226 0.000 -0.226 -0.421 -0.561 -0.643 ...
    -0.679 -0.692 -0.708 -0.746 -0.809 -0.887 -0.958 -1.000 -1.000 -0.958 ...
    -0.887 -0.809 -0.746 -0.708 -0.692 -0.679 -0.643 -0.561 -0.421 -0.226
];

figure;

plot(time_us, voltage, '-o', ...
     'LineWidth', 1.5, 'MarkerSize', 4);

grid on;

title('Oscilloscope - Distorted Waveform (15% THD)');
xlabel('Time (microseconds)');
ylabel('Voltage (V)');

ylim([-1.2 1.2]);
xlim([0 490]);

set(gca, 'XTick', 0:50:500);
set(gca, 'YTick', -1.0:0.2:1.0);
```

## Expected observations

- The waveform is no longer a perfect sine wave.
- The positive and negative peaks have a different shape from the ideal waveform.
- The peak-to-peak voltage remains 2 V.
- Harmonic components contribute to the distortion.

## Record your observations

Compare the distorted waveform with the waveform from Experiment 1.

What differences can you identify?

---

# 4. Experiment 3 – Fast Fourier Transform (FFT)

## Objective

Use the Fast Fourier Transform to convert the sampled voltage waveform from the time domain into the frequency domain.

Instead of displaying voltage against time, we display voltage amplitude against frequency.

The FFT allows us to identify the fundamental frequency and the harmonic components responsible for waveform distortion.

## Experimental parameters

| Parameter | Value |
|---|---:|
| Number of samples | 50 |
| Sampling interval | 10 µs |
| Sampling frequency | 100 kHz |
| Frequency resolution | 2 kHz |
| Nyquist frequency | 50 kHz |
| Fundamental | 2 kHz |
| Third harmonic | 6 kHz |
| Fifth harmonic | 10 kHz |

## GNU Octave program

```matlab
% Experiment 3 - FFT Frequency Spectrum

time_us = [
    0 10 20 30 40 50 60 70 80 90 ...
    100 110 120 130 140 150 160 170 180 190 ...
    200 210 220 230 240 250 260 270 280 290 ...
    300 310 320 330 340 350 360 370 380 390 ...
    400 410 420 430 440 450 460 470 480 490
];

voltage = [
    0.000 0.226 0.421 0.561 0.643 0.679 0.692 0.708 0.746 0.809 ...
    0.887 0.958 1.000 1.000 0.958 0.887 0.809 0.746 0.708 0.692 ...
    0.679 0.643 0.561 0.421 0.226 0.000 -0.226 -0.421 -0.561 -0.643 ...
    -0.679 -0.692 -0.708 -0.746 -0.809 -0.887 -0.958 -1.000 -1.000 -0.958 ...
    -0.887 -0.809 -0.746 -0.708 -0.692 -0.679 -0.643 -0.561 -0.421 -0.226
];

% Sampling parameters

N = length(voltage);
Ts = 10e-6;
Fs = 1 / Ts;

% Perform FFT

Y = fft(voltage);

% Single-sided amplitude spectrum

P2 = abs(Y / N);
P1 = P2(1:N/2+1);
P1(2:end-1) = 2 * P1(2:end-1);

% Frequency axis

frequency = Fs * (0:N/2) / N;

% Display FFT spectrum

figure;

stem(frequency, P1, 'filled', 'LineWidth', 1.2);

grid on;

title('FFT Frequency Spectrum');
xlabel('Frequency (Hz)');
ylabel('Voltage Amplitude (V)');

xlim([0 50000]);
set(gca, 'XTick', 0:2000:50000);

% Calculate THD using the third and fifth harmonics

THD = sqrt(P1(4)^2 + P1(6)^2) / P1(2) * 100;

fprintf('Fundamental amplitude: %.4f V\n', P1(2));
fprintf('Third harmonic: %.4f V\n', P1(4));
fprintf('Fifth harmonic: %.4f V\n', P1(6));
fprintf('Calculated THD: %.2f %%\n', THD);
```

## Expected observations

The spectrum should contain three principal frequency components:

| Component | Frequency |
|---|---:|
| Fundamental | 2 kHz |
| Third harmonic | 6 kHz |
| Fifth harmonic | 10 kHz |

The fundamental should have the largest amplitude.

The third and fifth harmonics are smaller components contributing to the overall distortion.

The calculated THD should be approximately 15%.

## Record your observations

1. Identify the fundamental frequency.
2. Identify the third and fifth harmonics.
3. Compare their amplitudes.
4. Observe how the harmonic components contribute to the distorted waveform.

---

# 5. Experiment Summary

The three experiments demonstrate how GNU Octave can be used for practical electronic signal analysis.

| Experiment | Description | Result |
|---|---|---|
| 1 | Oscilloscope display | Original sine wave |
| 2 | Harmonic distortion | 15% THD waveform |
| 3 | FFT analysis | Frequency spectrum |

## Further experiments

The following experiments can be added to this laboratory notebook:

1. Change the sampling interval and investigate its effect on the FFT.
2. Increase the sampling frequency.
3. Introduce additional harmonic components.
4. Compare 5%, 10%, 15% and 20% THD.
5. Investigate clipping and amplifier distortion.
6. Investigate noise and its effect on the frequency spectrum.
7. Compare FFT measurements with actual oscilloscope measurements.

---

# 6. Experiment 4 – AF Amplifier Frequency Response

## Objective

Investigate the frequency response of an electronic amplifier by applying a variable-frequency input signal and measuring its output voltage.

The signal generator will sweep from 100 Hz to 100 kHz. The input voltage will remain constant while the output voltage is measured at each frequency.

GNU Octave will display the results as a frequency spectrum.

## Experimental setup

**Equipment required:**

1. Signal generator.
2. Electronic amplifier under test.
3. Oscilloscope or AC voltmeter.
4. GNU Octave.
5. Connecting cables.

**Test configuration:**

Signal Generator → Amplifier → Output Measurement

## Experimental parameters

| Parameter | Value |
|---|---:|
| Start frequency | 100 Hz |
| Stop frequency | 100 kHz |
| Input voltage | 100 mV RMS |
| Frequency sweep | 100 Hz – 100 kHz |
| Measurement | Output voltage RMS |
| Number of measurements | 21 |

Keep the signal generator output voltage constant throughout the experiment.

## Experimental procedure

1. Connect the signal generator to the amplifier input.
2. Set the signal generator output to 100 mV RMS.
3. Set the initial frequency to 100 Hz.
4. Measure and record the amplifier output voltage.
5. Increase the frequency to the next measurement point.
6. Repeat until reaching 100 kHz.
7. Enter the measured frequencies and output voltages into the GNU Octave arrays.
8. Run the program to display the amplifier frequency response.

## Sample measurement data

The following values are illustrative sample measurements, not actual measurements from an amplifier.

| Frequency | Output voltage |
|---:|---:|
| 100 Hz | 0.70 V |
| 200 Hz | 0.89 V |
| 300 Hz | 0.94 V |
| 500 Hz | 0.98 V |
| 1 kHz | 1.00 V |
| 2 kHz | 1.00 V |
| 3 kHz | 1.00 V |
| 5 kHz | 1.00 V |
| 7 kHz | 0.99 V |
| 10 kHz | 0.98 V |
| 15 kHz | 0.95 V |
| 20 kHz | 0.89 V |
| 25 kHz | 0.85 V |
| 30 kHz | 0.80 V |
| 35 kHz | 0.76 V |
| 40 kHz | 0.73 V |
| 50 kHz | 0.66 V |
| 60 kHz | 0.59 V |
| 70 kHz | 0.53 V |
| 85 kHz | 0.48 V |
| 100 kHz | 0.43 V |

## GNU Octave program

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

## Expected observations

The first graph displays the amplifier output voltage against frequency.

The second graph displays the amplifier gain in decibels (dB).

You should be able to observe:

1. Low-frequency response.
2. The amplifier's normal operating frequency range.
3. High-frequency attenuation.
4. The frequencies at which the amplifier starts losing gain.

## Record your observations

1. At which frequency does the amplifier produce its maximum output voltage?
2. At what frequency does the output voltage start decreasing?
3. What is the amplifier's usable frequency bandwidth?
4. How does the amplifier behave at 100 Hz?
5. How does the amplifier behave at 100 kHz?

## Expected outcome

The experiment demonstrates how the frequency response of an electronic amplifier can be measured and visualised.

It also introduces the concept of amplifier bandwidth and the relationship between frequency, voltage gain and amplifier performance.

**Important:** This is a swept-frequency response measurement, not an FFT of a single waveform. It is the appropriate way to characterise an amplifier using a signal generator across a specified frequency range.

---

**End of Experiment 4**

# **7. Experiment 5 – Yagi Antenna Azimuth Polar Pattern**

## **Objective**

Measure and display the horizontal radiation pattern of a Yagi antenna.

The antenna will be rotated horizontally through 360 degrees in steps of 15 degrees. At each position, measure the received field strength in dB.

GNU Octave will use these measurements to produce an azimuth polar plot showing the antenna's directional characteristics.

## **Experimental setup**

1. Position a signal source at a suitable distance from the Yagi antenna.
2. Keep the signal source and its transmitted power constant.
3. Rotate the Yagi antenna horizontally.
4. Measure the received field strength at each 15-degree position.
5. Record all 24 measurements.
6. Enter the measurements into GNU Octave.
7. Generate the azimuth polar pattern.

## **Experimental parameters**

| Parameter              | Value                 |
| ---------------------- | --------------------- |
| Measurement range      | 360 degrees           |
| Measurement interval   | 15 degrees            |
| Number of measurements | 24                    |
| Reference direction    | 0 degrees             |
| Reference level        | 0 dB                  |
| Plot type              | Azimuth polar pattern |

**Direction convention:**

- 0° – Front of antenna (North/top of plot).
- 90° – Right side (East).
- 180° – Rear of antenna (South).
- 270° – Left side (West).

All measurements should be referenced to the maximum field-strength reading, which is defined as 0 dB. Other readings will therefore be negative dB values.

## **GNU Octave program**

The following example contains 24 sample measurements. These are illustrative values representing a directional Yagi antenna. Replace them with your actual measurements.

The strongest measurement is normalised to 0 dB.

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

## **Expected polar pattern**

The polar plot will show:

- Main radiation lobe at 0° (front).
- Side radiation lobes.
- Reduced radiation towards the rear at 180°.
- Measurement nodes connected to form a continuous pattern.

## **Recording your observations**

1. What is the strongest radiation direction?
2. What is the field strength at 90°?
3. What is the field strength at 180°?
4. What is the front-to-back ratio?
5. Are there any unexpected side lobes?

## **Understanding the results**

The difference between the front and rear measurements gives the antenna's front-to-back ratio.

For example, if the front is 0 dB and the rear is -25 dB:

\\[ F/B = 0-(-25)=25\text{ dB} \\]

This is an important characteristic when evaluating directional Yagi antennas.

## **Important measurement notes**

- Keep the transmitter power constant throughout the experiment.
- Keep the receiving antenna and measuring equipment fixed.
- Avoid nearby reflecting objects where possible.
- Allow the field-strength reading to stabilise before recording it.
- Use the same measurement method and reference for every angle.

**Note:** The polar plot uses a 30 dB radial offset because polar plotting requires non-negative radii. The labels translate those radii back into dB.

**End of Experiment 5**

