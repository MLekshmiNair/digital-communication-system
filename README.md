# Digital Communication System: Sending Audio over a Noisy Channel

A complete digital communication system built from scratch in Python, block by block, and used to send an audio signal through a noisy channel and reconstruct it at the receiver.

```
Transmitter:  audio ──► PCM ──► Huffman encoding ──► Hamming (7,4) encoding ──► M-PSK modulation
                                                                                       │
Channel:                                                                             + AWGN
                                                                                       │
Receiver:     audio ◄── reconstruction ◄── Huffman decoding ◄── Hamming decoding ◄── demodulation
```

## How it works

| Block | What it does |
|---|---|
| **PCM** | Quantizes the audio samples to 32 uniform levels (5 bits per sample with fixed-length coding). |
| **Huffman coding** (source coding) | Gives frequent levels short codewords and rare levels long ones, compressing the data close to its entropy. |
| **Hamming (7,4) coding** (channel coding) | Adds 3 parity bits to every 4 data bits, so any single bit error in a 7-bit block can be detected and corrected. |
| **M-PSK modulation** | Maps groups of bits to carrier phases with Gray coding. BPSK by default; QPSK and 8-PSK are also supported. |
| **AWGN channel** | Adds complex white Gaussian noise at a chosen SNR (Es/N0). |
| **Receiver** | Nearest-phase (maximum-likelihood) demodulation, syndrome-based Hamming decoding, Huffman decoding, and reconstruction of the audio samples. |

## Results

Results from the sample audio file (11.9 s, mono, 22,050 Hz) with 32 quantization levels and BPSK.

### Source coding

| | Bits per sample |
|---|---|
| Entropy of the quantized audio | 3.61 |
| Huffman average codeword length | 3.67 (98.3% efficient) |
| Fixed-length PCM | 5 |

Huffman coding reduces the data by **1.36×** compared with fixed-length PCM. Quantization to 32 levels gives a signal-to-quantization-noise ratio of 24.2 dB.

### Performance over the channel

![BER and audio sample errors vs SNR](images/performance_vs_snr.png)

| Es/N0 (dB) | BER before Hamming decoding | BER after Hamming decoding |
|---:|---:|---:|
| 0 | 7.9 × 10⁻² | 4.4 × 10⁻² |
| 2 | 3.7 × 10⁻² | 1.1 × 10⁻² |
| 4 | 1.3 × 10⁻² | 1.4 × 10⁻³ |
| 6 | 2.4 × 10⁻³ | 2.8 × 10⁻⁵ |
| 7 | 7.7 × 10⁻⁴ | 2.4 × 10⁻⁶ |
| 8 | 2.0 × 10⁻⁴ | 0 |

- The simulated BER before decoding matches the theoretical BER of BPSK.
- **Hamming decoding** reduces the BER by about 100× at 6 dB, and removes all errors from 8 dB upwards.
- From **7 dB**, the audio is reconstructed essentially perfectly.

![Transmitted and received audio at 6 dB](images/received_audio_6dB.png)

### Observations

- **Huffman coding is sensitive to bit errors.** One uncorrected bit error can make the decoder misread codeword boundaries, so the error spreads until it resynchronizes, and the decoded audio can gain or lose a sample. Every sample after such a slip is shifted, which is why the fraction of "wrong" samples stays high below 7 dB, even though the received audio at 6 dB looks and sounds almost the same as the original. Fixed-length PCM would keep each error to one sample, at the cost of 36% more bits.
- **Hamming (7,4) corrects single errors only.** With two or more errors in a 7-bit block it miscorrects, so its gain is small at low SNR and large once the channel BER is low.
- The SNR axis is Es/N0 per transmitted symbol. Hamming coding spends 7 channel bits per 4 information bits, so the energy per information bit is lower than per transmitted bit.

## Repository structure

```
├── digital_communication_system.ipynb   # the full transmitter-channel-receiver chain and evaluation
├── audio.wav                            # sample audio file (not my own recording, see below)
├── images/                              # result plots used in this README
└── README.md
```

## Getting started

### Requirements
- Python 3.9+
- NumPy, SciPy, pandas, matplotlib, librosa, soundfile

```bash
pip install numpy scipy pandas matplotlib librosa soundfile
```

### Run
1. Open `digital_communication_system.ipynb` in Jupyter or Google Colab.
2. Make sure `audio.wav` (or any WAV file) is next to the notebook, and set `AUDIO_PATH` if it has a different name.
3. Run all cells. The notebook plays the original and received audio, saves the received audio as a WAV file, and plots the performance over SNR.

All settings (quantization levels, modulation order, SNRs) are in the configuration cell.

## Audio file

The sample audio file `audio.wav` is **not my own recording**. It is a free example WAV file downloaded from an online source of sample files and is included only to demonstrate the system. Any WAV file can be used instead.

## Author

**M. Lekshmi Nair**
[GitHub](https://github.com/your-username) · [LinkedIn](https://www.linkedin.com/in/your-profile)
