# DDB Amp DSP Reference

This reference describes the DSP currently implemented in `Source/PluginProcessor.cpp`.
The companion [DSP formulas](./DSPformulas.svg) shows the core equations, and
[Frequency and Harmonics](./FrequencyAndHarmonics.svg) illustrates the frequency
landmarks and nonlinear harmonics.

## Signal order

1. Apply input gain and linked tanh saturation.
2. Apply the fixed 30 Hz, fourth-order Linkwitz-Riley high-pass filter.
3. Split at Crossover 1:
   - Low-pass output: four bass EQ peaks, bass saturation, bass compressor.
   - High-pass output: split again at Crossover 2 into Mid and High.
4. Process Mid with its gain and tanh saturation. Process High with its gain,
   optional distortion and RMS level compensation.
5. Sum Mid and High, apply the four-band High-End EQ, then the fixed 11 kHz,
   fourth-order Linkwitz-Riley low-pass filter.
6. Apply Full-Range Dynamics to the combined Mid/High path.
7. Sum the bass and Mid/High compressor outputs, apply Output Sum gain, and
   optionally process the result through cabinet convolution.

The fixed filters have no user parameters. Crossover and EQ frequencies, and
the 11 kHz low-pass cutoff, are limited to 45% of the current sample rate where
applicable. The input high-pass is fixed at 30 Hz.

## Filter and crossover behavior

The crossover filters are JUCE fourth-order Linkwitz-Riley filters
(24 dB/octave). Crossover 1 has a user range of 150–400 Hz and defaults to
250 Hz. Crossover 2 has a user range of 250–800 Hz and defaults to 400 Hz.

Let `f1` and `f2` be the effective crossover frequencies and `fs` the sample
rate:

```text
f1 = clamp(Crossover 1, 20 Hz, 0.45 * fs)
f2 = clamp(max(Crossover 2, f1 + 20 Hz), f1 + 1 Hz, 0.45 * fs)

Low  = LR4-lowpass(HPF30(Input), f1)
Upper = LR4-highpass(HPF30(Input), f1)
Mid  = LR4-lowpass(Upper, f2)
High = LR4-highpass(Upper, f2)
```

The bass EQ is a cascade of four peaking biquads at 60, 80, 120, and 150 Hz.
The High-End EQ is a cascade at 500 Hz, 1 kHz, 4 kHz, and 8 kHz. Each band has
an independent -12 to +12 dB gain, defaults to 0 dB, and uses `Q = 0.8`.

The fixed 11 kHz low-pass follows the High-End EQ and precedes Full-Range
Dynamics. Its effective cutoff is `min(11 kHz, 0.45 * fs)`.

## Saturation and distortion

The input and Mid/Bass saturation use the normalized tanh curve:

```text
S(x, d) = tanh(d * x) / tanh(d)
```

Input drive changes with the input gain setting `g`:

```text
Dinput = 1.2 + 0.8 * (g + 12) / 24
```

Thus the drive varies from 1.2x at -12 dB to 2.0x at +12 dB. The Mid and Bass
drive controls range from 1x to 10x; their Overdrive switches add 10x.

Bass saturation is blended with the unsaturated signal using Mix `m`:

```text
Bsat = Bass + m * (S(Bass, Dbass) - Bass)
```

`m` ranges from 0 to 1 (0–100%) and defaults to 1. The Bass Overdrive switch
defaults off.

High-band distortion is optional and defaults off. When enabled, its type is:

- **Tube:** the normalized tanh curve.
- **Hard Clip:** `clamp(d * x, -1, +1)`.
- **Fuzz:** `clamp((tanh(1.5 * u) + 0.2 * u^2) / (tanh(1.5) + 0.2), -1, +1)`,
  where `u = clamp(d * x, -1, +1)`.

The High Overdrive switch adds 10x to its 1–10x drive setting. When distortion
is enabled, level compensation estimates input and output power using a 50 ms
one-pole smoother. The estimated makeup is clamped to 0.25x–4x and smoothed
before being applied. This is level compensation, not a guarantee of
sample-by-sample loudness matching.

## Compressor model

Bass Compression and Full-Range Dynamics use the same fixed 4:1, hard-knee
compressor model, with independent envelope states. Each block calculates a
peak detector from the largest absolute channel sample for that branch. One
compressor gain is then applied to both channels.

For detector value `x`, envelope `e`, sample rate `fs`, and selected attack or
release time `tau` in milliseconds:

```text
a = exp(-1 / (0.001 * tau * fs))
e = a * e + (1 - a) * x
L = 20 * log10(max(e, 1e-6))

If L <= threshold: C = L
If L > threshold:  C = threshold + (L - threshold) / 4
Gain = 10 ^ ((C - L + makeup_dB) / 20)
```

Attack is selected while the detector is above the envelope; release otherwise.
There is no knee-width parameter. The compression meter displays a block peak
estimate of gain reduction.

Bass Auto Makeup defaults on; Full-Range Auto Gain defaults off. Both use the
same threshold-based estimate, independently of the live envelope:

```text
auto_makeup_dB = clamp(-0.75 * threshold_dB, 0, 24)
effective_makeup_dB = manual_makeup_dB + auto_makeup_dB
```

Manual makeup ranges from 0 to 24 dB. Auto Makeup is not an adaptive loudness
measurement; it is a fixed estimate derived from the threshold value.

## Output and cabinet

After both compressors:

```text
Output = (Bass * BassCompGain + MidHigh * MainCompGain)
         * 10 ^ (OutputSum_dB / 20)
```

Output Sum ranges from -24 to +24 dB and defaults to 0 dB. The former
independent Low-End Level and High-End Level controls are not part of the
current processor.

Cabinet convolution is enabled by default and selects `4x10 - D6.wav` by
default. The eight mono WAV impulse responses in `cabsims/` are embedded in
the plugin. JUCE convolution loads them in stereo mode with trimming and
normalization enabled. Cabinet selection is loaded asynchronously when the
selection changes; convolution itself is applied after Output Sum.

Bundled selections:

- `2x15 - 435.wav`
- `2x15 - 57.wav`
- `4x10 - 441.wav`
- `4x10 - 7b.wav`
- `4x10 - D6.wav`
- `8x10 - 57.wav`
- `8x10 - D6.wav`
- `8x10 - e602.wav`

The [cabinet response chart](./CabinetFrequencyResponses.svg) compares the raw
WAV spectra. Its curves are smoothed and normalized independently at 1 kHz;
JUCE's trimming means those curves are not an exact plot of the runtime result.

## Parameter defaults

| Section | Control | Range | Default |
|---|---|---:|---:|
| Input | Input Gain | -12 to +12 dB | 0 dB |
| Crossovers | Crossover 1 | 150 to 400 Hz | 250 Hz |
| Crossovers | Crossover 2 | 250 to 800 Hz | 400 Hz |
| Bass EQ | 60 / 80 / 120 / 150 Hz gains | -12 to +12 dB each | 0 dB each |
| Bass saturation | Drive | 1x to 10x | 1x |
| Bass saturation | Mix | 0 to 100% | 100% |
| Bass saturation | Overdrive | On / Off | Off |
| Bass compressor | Compressor | On / Off | On |
| Bass compressor | Threshold | -48 to 0 dB | -18 dB |
| Bass compressor | Attack / Release | 0.1–100 ms / 10–1000 ms | 10 / 120 ms |
| Bass compressor | Manual Makeup | 0 to 24 dB | 0 dB |
| Bass compressor | Auto Makeup | On / Off | On |
| Mid tone | Gain / Drive | -12 to +12 dB / 1x–10x | 0 dB / 1x |
| Mid tone | Overdrive | On / Off | Off |
| High tone | Gain / Drive | -12 to +12 dB / 1x–10x | 0 dB / 1x |
| High tone | Distortion | Tube / Hard Clip / Fuzz | Tube |
| High tone | Distortion / Overdrive switches | On / Off | Off / Off |
| High-End EQ | 500 Hz / 1 kHz / 4 kHz / 8 kHz gains | -12 to +12 dB each | 0 dB each |
| Full-Range Dynamics | Compressor | On / Off | On |
| Full-Range Dynamics | Threshold | -48 to 0 dB | -12 dB |
| Full-Range Dynamics | Attack / Release | 0.1–100 ms / 10–1000 ms | 10 / 120 ms |
| Full-Range Dynamics | Manual Makeup | 0 to 24 dB | 0 dB |
| Full-Range Dynamics | Auto Gain | On / Off | Off |
| Output | Output Sum | -24 to +24 dB | 0 dB |
| Cabinet | Cabinet Simulation | On / Off | On |
| Cabinet | IR | Bundled IR list | 4x10 - D6.wav |

The Mid and High Tone / Drive knobs in the UI are linked macros over two
separate host parameters. The macro spans -12 dB to +12 dB gain. Drive stays
at 1x through the lower half of the macro travel and rises to 10x through the
upper half.
