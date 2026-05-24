The most important things to consider before starting a model is to figure out what your model will actually be changing about the low-resolution audio. Are you trying to remove noise? Recreate missing frequencies? Some of both? Think about what the characteristics of the audio are.

It's likely you're using this to process one of the following types of audio:

- Audio degraded by sample rate conversion, data compression, etc.
- Audio degraded by some kind of transmission (radio, phone, etc.)

## Getting Audio

While you can technically use any audio you like for training, if you expect to share your data set with others (or have others contribute), I recommend using royalty-free audio from places like the Free Music Archive (be sure to check the license for the tracks being used) or Project Gutenberg. Be sure that the fidelity of the recordings matches the purpose of your model (for example, some audiobook recordings on Project Gutenberg have a low sample rate, and should be avoided if your goal is to restore audio to full CD quality).

## Data Collection

If your data only needs to be transformed in the digital domain (sample rate conversion, bit depth, data compression etc.) you can likely use some batch processing to convert the audio from one format to another. If your data need to go through one or more analog stages, you'll want to likely have a setup where the audio is played from a device, then the raw and low-resolution audio are recorded **simultaneously** to the same device. This typically means:

1. A playback device such as a computer, CD player, or other similar device to play the training audio.
2. A device with multiple outputs, such as a mixer. Alternatively, some computers and audio players have multiple outputs, or a headphone splitter may also work, but it helps to have the ability to adjust the audio levels for both paths.
3. A device that accepts and records multiple stereo inputs simultaneously (such as the Zoom H4N or Tascam DR-40).

Other things to keep in mind:

* All devices should typically be set to a "flat" EQ when possible, unless your model is intended to add/remove such a change.
* If your workflow involves an intermediate analog storage medium (such as cassette tape or reel-to-reel), you will likely need to use a device that includes a feature to monitor the audio just recorded onto the tape during recording. This is typically known as a "three-head" device because it has separate heads for erasing, recording, and playing back the audio. The audio will still drift by a few samples here and there over the course of the recording, but should remain relatively consistent.

## Dataset Processing

Regardless of what your model is designed to do, you'll want to make sure that the high and low-resolution audio are correctly aligned:

1. **To the nearest sample:** This can be tricky because some file formats add padding to the beginning and/or end of the file. You'll want to use an audio editor to get the files as close as possible, then export the files to the same format (such as .wav). If your data used an intermediate analog medium (cassette, reel-to-reel, etc.), you'll want to re-check the spacing for each track in your audio editor. It may be useful to invert the phase of one file to find what position provides the most cancellation. However...
2. **In the the same phase:** Audio is a set of alternating high and low pressure values. It's possible to invert those values around the y axis and still have things sound pretty much the same (unlike inverting an image), so be sure to examine the waveforms to see if you need to swap phases. This tends to be an issue with audio that is transmitted in the analog domain.
3. **At the same speed:** This might seem like a given as long as you're not working with analog tape, vinyl, etc., but actually digital recorders can produce slight variations between recording sessions and between devices. As such, I recommend using a device that supports recording four or more channels **simultaneously** so you can record the raw audio and transmitted audio.
4. **At similar volumes:** This is definitely something that can be fixed in post, but it helps to have some parts that will be similar enough that you can compare volumes between the high and low-resolution audio. If your low-resolution audio will have significant noise, your high-resolution audio should probably be a bit softer to compensate.

To make all this easier, I've created a [set of test tones](https://www.mediafire.com/file/bl6h8axcoyawydn/Track_calibration_tones.wav/file) that you can put at the beginning of tracks to aid in alignment. It starts with a few clicks, followed by tones at 440, 880, and 1320 hz.

## Selecting Losses & Discriminators

I generally recommend using the stft loss in combination with the msd melgan discriminator, which seems to produce results with fairly natural sound, though you will need to adjust the relative weights of the to get a proper balance. If your data is two-channel, the stereo loss can be useful (even if your audio is mono in nature). The initial learning rate should be in the -4 or -5 exponent range (too low can result in a case where the output sound is a series of soft buzzes), and set the discriminator learning rate at the same or a slightly lower value.

If your audio has an intermediate analog stage (cassette, reel-to-reel, etc.), **do not** use the L1, L2, or Stereo losses, as these rely on a precise alignment that these formats (even on a three-head setup) cannot maintain.