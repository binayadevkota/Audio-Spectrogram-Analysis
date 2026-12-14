# Audio Spectrogram Analysis in MATLAB

This project builds spectrograms from a 40-second audio clip using the FFT,
a Hann window, and 50% overlap. It compares window lengths of 256, 2,048,
and 16,384 samples to show how shorter windows make it easier to locate
brief sounds and longer windows make it easier to distinguish nearby frequencies.

The script also compares spectra with and without a Hann window, examines
a sustained tone, and plots the average spectrum of the recording.

## How to run

Place a 40-second audio clip named `music_40s.mp3` in the MATLAB current
folder, then run `audio_spectrogram_analysis.m`. The script uses Signal
Processing Toolbox to resample audio above 22,050 Hz.
