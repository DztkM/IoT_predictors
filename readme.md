# Models for IoT course project, AGH ISI 2025-2026

## AFib / irregular rhythm

### Source:
[dataset](https://physionet.org/content/pulse-transit-time-ppg/1.1.0/)

```
Mehrgardt, P., Khushi, M., Poon, S., & Withana, A. (2022). Pulse Transit Time PPG Dataset (version 1.1.0). PhysioNet. RRID:SCR_007345. https://doi.org/10.13026/jpan-6n92
```

### Signals to use from the dataset:
+ `pleth_1`: MAX30101 (MAX30102) red wavelength PPG from the distal phalanx (first segment) of the left index finger palmar side (arbitrary units, 500Hz)
+ `pleth_2`: MAX30101 (MAX30102) infrared wavelength PPG from the distal phalanx (first segment) of the left index finger palmar side (arbitrary units, 500Hz)
+ `peaks`: The annotated ECG R peak (1 = peak, 0 = no peak)

### RR Interval Extraction From the Dataset
+ ECG R-peaks should be used as a reference to obtain accurate RR intervals.
```
RR1 = t2 - t1
RR2 = t3 - t2
RR3 = t4 - t3
...
```
+ PPG signals should processed to extract pulse-to-pulse intervals, which represent the information available at inference time on a MAX30102 sensor.
```
RR_ppg1 = p2 - p1
RR_ppg2 = p3 - p2
...
```
+ HRV features should be computed from RR intervals in both cases, ensuring physiological consistency between training and deployment.

### Features:
HRV features computed from PPG RR:
+ Time-domain features quantify beat-to-beat variability using statistical measures of RR intervals.
+ Frequency-domain features describe the distribution of RR interval variability across low- and high-frequency bands.
+ Non-linear features measure the complexity and irregularity of RR interval dynamics.

### Target:
HRV-based rhythm label (from ECG RR):
+ 0 = regular rhythm
+ 1 = irregular rhythm (AFib-like)


### TLDR:
```
                TRAINING
ECG peaks -> RR_ecg -> HRV_ecg -> TARGET
PPG       -> RR_ppg -> HRV_ppg -> MODEL INPUT

                INFERENCE
PPG -> RR_ppg -> HRV_ppg -> PREDICTION
```