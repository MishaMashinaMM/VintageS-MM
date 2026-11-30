# Reverb gain-staging investigation / experimental fix

Branch: `fx-gain-fix` (base `e8f177b0d828deb0d839bba7ad40d0dedcbdfb21`). No merge to main.

## Diagnosis
- `fx_pan()` halves track insert input and `fx_atmos_out()` doubles its output. Global CHAIN/SPLIT sends bypass this protection and sum post-fader tracks before FX.
- `fx_reverb()` clipped injection to ±16000 and allpass/FDN writes to ±32767. A bounded final output does not establish that the tank is clean.
- Wet return multiplied by (724 + 3*DEPTH)/256 (2.83–4.32x), then unconditional tanh; DEPTH changes loudness as well as decay/damping.
- A direct reverb send used the insert wet/dry crossfade, then the mixer added that signal to its dry mix, duplicating dry at partial MIX.

## Changes
- Preserve 8-line FDN, modulation, decay coefficients, FS/8 processing, 4096-byte tank, parameter IDs and storage layout.
- Scale post-decimator injection by 1/8 for inserts (after existing insert attenuation) and 1/32 for global reverb. Linear injection to ±4096 then soft knee; replace allpass/FDN hard rails with a linear-to-24576 soft knee using existing TANH_Q15.
- Fixed wet makeup 7x insert / 3x global, independent of DEPTH; linear return to ±12288 then bounded soft knee, protecting the subsequent insert ×2 restore. Global reverb will be intentionally quieter than before; calibrate by listening.
- For SPLIT reverb and reverb as first active CHAIN stage, crossfade from silence (wet-only), not a duplicated dry send. Later serial FX retain ordinary crossfades. Other FX types and reverb after another active CHAIN stage are intentionally not reworked.
- Added host regression `reverb_hot_send()` to `tests/fx_test.c` for both send modes, no pre-reflection dry leak, hot sustained input, tank rail bounds, output knee and nonzero wet output.

## Validation / next steps
Source and diff inspected. An approximate numerical model of the original tank reproduced frequent pre-clamp excursions on hot inputs; it informed the headroom changes, but is not a compiled regression or hardware result. Final firmware build, full host tests, and FM1 listening/CPU testing are not verified. Run existing FX suite (including reverb_presence), device build, and compare dry vs 100%-wet at matched loudness on a loud DX7/Juno chord and four tracks sending simultaneously. Measure pre-knee excursions and wet return RMS/THD; a soft knee is not proof of distortion-free operation. If still distorted, distinguish insert front-end clipping, tank/return saturation, duplicated dry in other FX configurations and master limiter. Do not blindly raise wet makeup or change feedback gains. Other FX (notably ECHO/ROOM) still have hard-clamped memories and need their own audit.
