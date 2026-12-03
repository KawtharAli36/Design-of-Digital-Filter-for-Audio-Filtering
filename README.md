EADME
 · MD
# Digital Filter Design for Audio Noise Reduction (MATLAB)
 
A MATLAB project that designs a digital filter to suppress high-frequency noise in an audio recording while preserving the important features of the original signal.
 
## Overview
 
Noisy audio can be cleaned by removing the frequency bands where noise dominates. This project:
 
1. Loads an audio file in MATLAB and converts it into an analysable signal.
2. Analyses the signal with three complementary methods to locate the noise.
3. Designs a digital filter using MATLAB's **Filter Designer** (`filterDesigner`) tool.
4. Applies the filter and compares the original and filtered signals in the time and frequency domains.
 
## Analysis Methods
 
| Method | Purpose |
|--------|---------|
| **Spectrogram** | Time-frequency view of the signal, showing how noise patterns change over time. |
| **Power Spectral Density (PSD)** | Quantifies signal power across frequency, revealing where noise predominates. |
| **Fast Fourier Transform (FFT)** | Breaks the signal into its constituent frequencies to precisely identify noisy bands. |
 
## Filter Design
 
The filter is designed in MATLAB's `filterDesigner` to attenuate high-frequency noise while keeping the useful low-frequency content. The zeros and poles are adjusted iteratively until the required frequency response is achieved, balancing noise rejection against audio clarity. The final filter is evaluated using frequency response plots.
 
> Add your filter specifications here, e.g. filter type (FIR/IIR), design method, order, sampling frequency, passband/stopband edges, and attenuation.
 
## Results
 
### Time Domain
The filtered signal shows a clear reduction in the noise floor between the main audio bursts. Peak amplitude drops from about ±1.0 in the original to about ±0.4 after filtering.
 
![Time domain comparison](images/time_domain.png)
 
### Frequency Domain (FFT)
The original spectrum contains significant energy across a wide band, including high frequencies. After filtering, the energy is concentrated at low frequencies (roughly below 6 kHz), and the high-frequency noise is strongly attenuated.
 
![FFT comparison](images/fft.png)
 
### Spectrograms
The original spectrogram shows broadband noise extending to high frequencies for the full duration of the clip. The filtered spectrogram retains energy only in the low-frequency region, confirming that the noise is suppressed consistently over time.
 
![Spectrogram comparison](images/spectrogram.png)
 
## Requirements
 
- MATLAB (R2019b or later recommended)
- Signal Processing Toolbox (required for `filterDesigner`, `spectrogram`, and `pwelch`)
 
## Conclusion
 
The project demonstrates a practical use of digital filtering for audio. By combining spectrogram, PSD, and FFT analysis to locate noise, and then tuning a filter's poles and zeros, high-frequency noise is substantially reduced while the main audio content remains intact, improving quality in noisy recordings.

