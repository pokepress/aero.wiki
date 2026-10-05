## Losses
### L1
Standard L1 loss that compares the generated waveform to the ground truth waveform and measures the absolute distance.
### L2
Standard L2 loss that compares the generated waveform to the ground truth waveform and measures the distance and takes its square (for example if the generated sample is at 0.5 and ground truth is at 0.6, the L2 loss would be 0.01)
### STFT
Uses Torchaudio's STFT function to calculate magnitude and phase values for a series of frequency bins, computing the difference between the generated and ground truth sound.

Parameters/Modifiers:
* stftcustom: Allows for setting a range of frequencies to pay attention to, defined in the stftcustom_start and stftcustom_end values. 0.0 is 0 hz, 1.0 is the Nyquist frequency.
* stft_mag_weight_shift: Determines whether the loss increases for frequencies that are too loud (set this to less than 0), or too soft (set this to greater than 0). must be > -1 and < 1. Setting this to a negative number (perhaps between -0.1 and -0.2) can help if the process is producing too many artifacts, or if it's not removing defects from the source lq audio as well as you like, but it will (probably) also decrease how much frequencies are reconstructed.
* stft_sc_factor: Weight for spectral convergence loss. Measures loss both in terms of magnitude and phase.
* stft_mag_factor: Weight for magnitude loss
* stft_trans_factor: Weight for "transient/transitional" loss. Measures whether frequency components increase/decrease at the correct times.
* stft_phase_weight: Weight for phase portion of STFT loss.
* lr_penalty: For certain losses (STFT and fuzzy stereo), penalizes the model if it has altered values to be worse than the LR version.

### DC Offset
Measures the difference in average value between the generated and ground truth signal.

### Stereo
For two-channel outputs, calculates the **difference** between the two channels and compares the generated audio to the ground truth.

### Fuzzy Stereo
Instead of comparing every sample, groups ranges of samples and compares that way. Useful for cases where the audio can be aligned closely, but not consistently to one sample (such as analog audio from a three-head deck).

## Discriminators (in progress)
### MSD
### MPD (Multi-Period Discriminator)
Analyzes consecutive sub-segments of a clip to find patterns and uses those to differentiate true audio from generated audio.
### MSD Melgan
I find this discriminator can be helpful early in training, but later in training the generator will attempt to fool it by putting in components at/near a specific frequency, which sounds quite odd. Consider reducing the weight if you run into this issue.
### Hifi