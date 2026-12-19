# NeuroAmp

A neural amp loader with a cabinet section, a simple tone stack and an optional online library. It plays [Neural Amp Modeler](https://github.com/sdatkinson/NeuralAmpModelerCore) models (`.nam`), then an impulse-response cabinet, and works as a VST3 plugin for Windows 64-bit.

![NeuroAmp user interface](images/neuroamp.png)

## Signal path

`input (L / R / L+R) → INPUT → [EQ before] → noise gate → model → [EQ after] → OUTPUT → cabinet → cab level`

## Features

- **Models.** Loads any `.nam` file (WaveNet, LSTM, ConvNet, A2 and containers). Drop a file onto the window, or step through a folder with the arrow buttons. Models trained at 48 kHz are resampled automatically to the host rate; the latency is reported to the host.
- **Input and output.** Input level of ±24 dB, optional calibration to the model's reference level, optional loudness normalization.
- **Noise gate** in front of the model, like a pedal in front of an amplifier: threshold and release.
- **Tone.** Bass, mid with sweepable frequency, treble, presence, low cut and high cut. The EQ can sit before the model (it changes what gets distorted) or after it. A curve shows the tone and the cabinet response.
- **Cabinet.** Any mono or stereo impulse response (`.wav`, `.aif`, up to 12 s). Without a file a built-in simple cabinet made from filters is used. Cab level of ±12 dB, or switch it off.
- **Session recall.** The model and the impulse response are stored inside the host session, so a project opens on another computer without the files.
- **Presets** that remember the model and the cabinet, and MIDI CC learn on every knob (right click).
- **Online library.** Models, impulse responses and presets can be fetched by pressing a button. Nothing is sent or downloaded until you press it; only HTTPS is used, and every file is checked against the size and SHA-256 in the list and against its real content type before it is saved. Without internet the plugin works as usual.

## Status

Early version. VST3 for Windows 64-bit. AAX is planned. A release will follow when the Windows build has been tested.

## Third-party software

The model engine is Neural Amp Modeler Core (MIT licence) with Eigen (MPL 2.0). See `THIRD_PARTY_NOTICES.txt`.

VST is a trademark of Steinberg Media Technologies GmbH.
