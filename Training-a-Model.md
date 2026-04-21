## Data Prep

It's likely you're using this to process one of the following types of audio:

- Audio degraded by sample rate conversion, data compression, etc.
- Audio degraded by some kind of transmission (radio, phone, etc.)

In either case, you'll want to make sure that the high and low-resolution audio are correctly aligned:

1. **To the nearest sample:** This can be tricky because some file formats add padding to the beginning and/or end of the file. You'll want to use an audio editor to get the files as close as possible, then export the files to the same format (such as .wav). It may be useful to invert the phase of one file to find what position provides the most cancellation. However...
2. **In the the same phase:** Audio is a set of alternating high and low pressure values. It's possible to invert those values around the y axis and still have things sound pretty much the same (unlike inverting an image), so be sure to examine the waveforms to see if you need to swap phases. This tends to be an issue with audio that is transmitted in the analog domain.
3. **At the same speed:** This might seem like a given as long as you're not working with analog tape, vinyl, etc., but actually digital recorders can produce slight variations between recording sessions and between devices. As such, I recommend using a device that supports recording four or more channels **simultaneously** so you can record the raw audio and transmitted audio.
4. **At similar volumes:** This is definitely something that can be fixed in post, but it helps to have some parts that will be similar enough that you can compare volumes between the high and low-resolution audio. If your low-resolution audio will have significant noise, your high-resolution audio should probably be a bit softer to compensate.

To make all this easier, I've created a [set of test tones](https://www.mediafire.com/file/bl6h8axcoyawydn/Track_calibration_tones.wav/file) that you can put at the beginning of tracks to aid in alignment. It starts with a few clicks, followed by tones at 440, 880, and 1320 hz.

### Other Tips ###

When recording audio, it helps to record the ground truth and low quality audio at the same time to the same device (hence the four-channel suggestion earlier). For formats like cassette tape, you'll want to use a three-head deck to make it possible to record audio as it's being written to the tape.

## Selecting Losses & Discriminators

I generally recommend using the stft loss in combination with the msd melgan discriminator, which seems to produce results with fairly natural sound, though you will need to adjust the relative weights of the to get a proper balance. If your data is two-channel, the stereo loss can be useful (even if your audio is mono in nature). The initial learning rate should be in the -4 or -5 exponent range (too low can result in a case where the output sound is a series of soft buzzes), and set the discriminator learning rate at the same or a slightly lower value.