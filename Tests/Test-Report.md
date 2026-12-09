# DDB Amp Test Report

## Scope and method

Tests were run on the Windows x64 Release build with the offline JUCE harness
`DDBAmp_Validation`. It instantiates `DDBAmpAudioProcessor` and calls
`processBlock` directly; CTest registers the run as
`DDBAmp_OfflineValidation`. The harness regenerates the SVG charts in this
directory.

These are repeatable processor/DSP checks, not DAW or plug-in-wrapper
certification. No third-party host or analyzer was used. Measurements below
are from one local run at 44.1 kHz. Callback timings are machine- and
system-load-dependent and are not a real-time guarantee.

## Frequency and phase response

The harness renders 49 logarithmically spaced tones from 20 Hz to 20 kHz. Each
tone settles for 250 ms, then the output fundamental is measured over 200 ms
using a least-squares sine/cosine fit. Phase is input-to-output and wrapped to
±180°.

Settings: stereo processor with identical signals on both channels; EQ gains
at 0 dB; Bass saturation Mix at 0%; compressors and cabinet disabled. The
fixed input saturation, Mid/High saturation, crossovers, 30 Hz high-pass, and
11 kHz low-pass remain active. This is the complete processor response at
these settings, not an isolated filter plot.

![Measured neutral frequency response and phase](./Response-Phase.svg)

Measured gain was -10.86 dB at 20 Hz, +4.85 dB at the nearest sweep point
(973.9 Hz), and -61.93 dB at 20 kHz. The midband level includes the fixed
input saturation's small-signal gain; it is not normalized to 0 dB. The
low- and high-frequency roll-offs confirm the fixed filters are active.

## EQ target-band checks

Each band was set to +6 dB and compared with its flat baseline at the center
frequency. One off-band point was also checked for each band.

| EQ band | Measured change at center | Off-band check |
|---|---:|---:|
| Bass 60 Hz | +5.98 dB | 1 kHz: 0.00 dB |
| Bass 80 Hz | +5.95 dB | 1 kHz: 0.00 dB |
| Bass 120 Hz | +5.81 dB | 1 kHz: 0.00 dB |
| Bass 150 Hz | +5.64 dB | 500 Hz: -0.13 dB |
| High-End 500 Hz | +6.19 dB | 200 Hz: +1.43 dB |
| High-End 1 kHz | +5.99 dB | 250 Hz: +1.61 dB |
| High-End 4 kHz | +6.00 dB | 1 kHz: +0.60 dB |
| High-End 8 kHz | +6.00 dB | 1 kHz: +0.12 dB |

The automated checks require a target increase between +2 and +9 dB and an
off-band change below 2 dB. All eight bands passed.

## Harmonics and aliasing

A 0.4-peak sine at 14,131.16 Hz was rendered with the cabinet and compressors
disabled and the High-Band distortion enabled at 10x drive. Each distortion
type was measured after a 500 ms warm-up using a 65,536-sample exact-bin DFT.
The third harmonic (42,393.48 Hz) folds to approximately 1,706.51 Hz at
44.1 kHz; the reported levels are relative to the output fundamental.

![Measured distortion harmonics and folded components](./Harmonics.svg)

| High distortion type | 2nd harmonic | 3rd harmonic / folded component |
|---|---:|---:|
| Tube | -165.11 dBc | +7.07 dBc |
| Hard Clip | -165.98 dBc | +7.48 dBc |
| Fuzz | -42.12 dBc | +7.59 dBc |

The near-absent second harmonic for Tube and Hard Clip is consistent with
their symmetric transfer curves; the asymmetric Fuzz curve produces a
measurable second harmonic. The folded component is measured after the fixed
11 kHz low-pass. Its positive dBc value is relative to the already attenuated
14.1 kHz fundamental, not an absolute level. The processor has no internal
oversampling stage, and this test confirms that some nonlinear aliasing
remains in-band.

## Full-Range Dynamics and callback timing

For the compressor test, a 1 kHz sine stepped from 0.01 peak to 0.4 peak for
500 ms and back to 0.01 peak. Full-Range Dynamics was enabled with a -24 dB
threshold, 10 ms attack, 120 ms release, and Auto Gain off. The Bass
Compressor and cabinet were disabled. Gain is output/input RMS in successive
10 ms windows.

![Full-Range compressor attack and release](./Dynamics.svg)

The quiet baseline and recovered gain were both +4.84 dB. Gain was -6.73 dB
10 ms into attack and settled to -10.09 dB at the high level. It had recovered
to -2.88 dB 10 ms into release. The automated assertions verify high-level
gain reduction, an attack transition, release recovery, and return within
2 dB of the quiet baseline.

Callback timing was measured using 500 stereo `processBlock` calls after 200
warm-ups, with the cabinet enabled and the default `4x10 - D6.wav` IR selected.
The percentage is average callback time divided by the available buffer-time
budget; it is not DAW-reported CPU use.

![Offline callback timing by buffer size](./Plugin-CPU-Timing.svg)

| Buffer size | Average | P95 | Average buffer-time budget |
|---:|---:|---:|---:|
| 32 | 92.09 µs | 123.50 µs | 12.692% |
| 64 | 81.22 µs | 114.00 µs | 5.597% |
| 128 | 106.62 µs | 152.40 µs | 3.673% |
| 256 | 192.72 µs | 293.70 µs | 3.320% |
| 512 | 373.53 µs | 611.70 µs | 3.217% |

These are single-run local measurements. They exclude the DAW, VST3 wrapper,
editor, and other system load; do not treat them as a cross-machine benchmark.

## DC, state, and layout checks

A constant 0.1 input was rendered for 500 ms before measuring the next 200 ms.
The output mean was `-4.60e-31`, consistent with the fixed 30 Hz input
high-pass attenuating steady DC. This plugin does not implement a separate
output DC blocker.

The automated checks also confirmed:

- Mono and stereo layouts are supported; 5.1 is rejected.
- The default cabinet is `4x10 - D6.wav` and cabinet simulation defaults on.
- Output Sum defaults to 0 dB; one host program is exposed.
- Input Gain, Bass EQ, and High distortion type survive state save/restore.
- All response, EQ, harmonic, dynamics, DC, and state/layout assertions passed
  in the final CTest run.

## Running the tests

```powershell
cmake -S . -B build
cmake --build build --config Release --target DDBAmp_Validation
ctest --test-dir build -C Release --output-on-failure
```

The CTest run updates `Response-Phase.svg`, `Harmonics.svg`, `Dynamics.svg`,
and `Plugin-CPU-Timing.svg` in this directory. CPU figures and other
environment-sensitive measurements will vary between runs.
