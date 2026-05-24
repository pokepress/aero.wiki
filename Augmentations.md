* **vary_volume:** Randomly adjusts volume of lq and gt clips to between 50 and 100% of original volume.
* **randomize_phase:** Randomly flips the waveform of the lq and gt clips.
* **swap_channels:** Randomly swaps the audio channels in the lq and gt clips. (Stereo only)
* **mixup:** Randomly mixes the lq and gt clips with audio from another audio clip in the batch at a ratio of between 40 and 60%.
* **lowpass_lr:** Randomly lowpasses lr audio within the top octave (sample rate/2 to sample rate/4). May be useful when sample rate of lr audio significantly exceeds fidelity of lr audio (such as AM or phone audio) so model learns to work with or without data above it.
* **highpass_lr:** Randomly highpasses lr audio within low frequencies (sample rate/200 to 0). May be useful for formats like telephone and AM radio.
* **compression:** Randomly applies mp3 or ogg compression to the lq audio.