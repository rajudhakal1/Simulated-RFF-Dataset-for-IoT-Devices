# Simulated-RFF-Dataset-for-IoT-Devices
# Simulated Radio Frequency Fingerprinting Dataset for IoT Devices

This dataset consists of In-phase (I) and Quadrature (Q) samples collected from 25 simulated Internet of Things (IoT) devices using MATLAB. The simulation involves the transmission and reception of IEEE 802.11 Wireless Local Area Network (WLAN) beacon frames with different RF hardware impairments, including phase noise, DC offset, and frequency offset. The WLAN beacon frames were generated using a carrier frequency of 5 GHz and a channel bandwidth of 20 MHz.

To simulate device-specific RF characteristics, different hardware impairment values were randomly assigned to each IoT device. The DC offset ranged from -50 to -32 mV, the phase noise ranged from 0.01 to 0.3 radians, and the frequency offset ranged from -4 to 4 MHz. Each simulated IoT device was assigned a unique Medium Access Control (MAC) address.

The generated WLAN beacon frames were transmitted through a Rayleigh fading multipath channel with Additive White Gaussian Noise (AWGN) at a Signal-to-Noise Ratio (SNR) of 20 dB. At the receiving end, the received signals were processed to extract the Legacy Long Training Field (L-LTF) portion of each frame, consisting of 160 complex I/Q samples. A total of 10,000 frames were collected from each of the 25 simulated IoT devices, resulting in 250,000 frames and approximately 600 MB of RF data.

The dataset was used to evaluate a Siamese network-based Radio Frequency Fingerprinting (RFF) approach for identifying known IoT devices and detecting unknown devices. In the experiment, 20 devices were considered known devices and the remaining five were considered unknown devices and excluded from the training process. The known-device data were divided into training, validation, and test sets using a 70:10:20 ratio. The proposed Similarity-Based Device Identification and Outlier Detection Algorithm (SDIODA) achieved an overall accuracy of nearly 100% in identifying known devices and detecting unknown devices under the evaluated simulation conditions.

## Dataset Configuration

| Parameter | Value |
|---|---|
| Simulation platform | MATLAB |
| Wireless communication standard | IEEE 802.11 WLAN |
| Transmitted frame type | WLAN beacon |
| Number of simulated IoT devices | 25 |
| Carrier frequency | 5 GHz |
| Channel bandwidth | 20 MHz |
| DC offset | -50 to -32 mV |
| Phase noise | 0.01 to 0.3 radians |
| Frequency offset | -4 to 4 MHz |
| Channel model | Rayleigh fading multipath |
| Noise model | AWGN |
| Signal-to-Noise Ratio (SNR) | 20 dB |
| Extracted signal portion | L-LTF |
| Complex I/Q samples per frame | 160 |
| Number of frames per device | 10,000 |
| Total number of frames | 250,000 |
| Dataset size | Approximately 600 MB |

## Dataset Applications

This dataset can be used for research in the following areas:

- Radio Frequency Fingerprinting (RFF)
- IoT device identification and authentication
- Known-device identification and unknown-device detection
- Open-set classification
- Siamese network-based RF fingerprinting
- Physical-layer security
- Machine learning and deep learning-based wireless device authentication

## If you use this dataset, please cite the following article:

Dhakal, R., Devkota, B. P., & Kandel, L. N. (2025). Radio Frequency Fingerprinting With Siamese Network. *2025 International Conference on Computing, Networking and Communications (ICNC)*, Honolulu, HI, USA, pp. 212–216. [https://doi.org/10.1109/ICNC64010.2025.10993537](https://doi.org/10.1109/ICNC64010.2025.10993537)

## Original Dataset Repository

The dataset was originally made publicly available through the following GitHub repository:

[https://github.com/POUDELB2/RF_Fingerprinting_Dataset](https://github.com/POUDELB2/RF_Fingerprinting_Dataset)
