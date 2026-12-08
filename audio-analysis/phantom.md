# Phantom: measurement-led mixing instruction

Upstream: [fadelabs/phantom](https://github.com/fadelabs/phantom) (AE-034). README inspected December 7, 2026. AGPL-3.0 according to upstream documentation; use as an external tool without copying source. Review upstream license for redistribution or modified network service obligations.

## Installation and commands
macOS/Linux, Python 3.11–3.13; Windows unsupported per upstream due to Essentia. Install uv, then run:
```bash
uv tool install phantom-audio --python 3.13
phantom doctor
phantom analyze mix.wav
phantom analyze mix.wav --json
phantom compare mix.wav --reference reference.wav
phantom serve
```
Optional processing extra: `uv tool install --force 'phantom-audio[processing]' --python 3.13`. The all extra adds Matchering and Demucs/PyTorch, with larger dependencies and model downloads. Format conversion needs ffmpeg. Keep original audio untouched. Use exported WAV from Pro Tools; no Pro Tools control bridge verified. MCP stdio executable: phantom-mcp. Use the upstream assistant setup instructions.

## Measurement interpretation
- Integrated LUFS: perceptually weighted program loudness, not a mandatory mixing target.
- True peak: estimated reconstructed waveform peak, not identical to sample peak.
- Crest factor: peak-to-RMS difference; low values may reflect instrumentation or intentional limiting.
- Spectral centroid: frequency-weighted spectral center, sensitive to signal and analysis conventions. Rolloff: frequency below which a configured proportion of spectral energy lies; verify implementation and percentile before interpreting values.
- Spectral flatness: geometric-to-arithmetic power ratio under common definitions; noise-like spectra tend toward higher flatness. Exact computation and averaging must be checked before comparing.
- Stereo correlation: relationship between channels; negative values merit mono listening but do not alone diagnose a fault.
- Masking: Phantom ranks pairs using weighted octave-band overlap. It is not a direct test of perception or instrument audibility.
- Phase comparison: timing and correlation may suggest cancellation; verify by auditioning combined signals.
- Clipping, noise, hum, DC and tonal flags are screening tools, not conclusive diagnoses.

## Student workflow
Export full mix and time-aligned stems from Pro Tools. Record sample rate, version, analysis settings, section and reference. Ask the student what they hear before examining measurements. Identify one hypothesis, explain its mechanism, propose a reversible stock-plugin or routing experiment, match playback loudness, compare mono and stereo, then re-export and remeasure. Never infer individual track faults solely from a stereo mix. Do not use a full-mix genre profile as a stem target. Do not promise to reconstruct clipped audio. Save before/after findings only with permission.

## Troubleshooting and limitations
Run phantom doctor for settings and executable issues. Supported analysis input includes mono/stereo WAV, FLAC, AIFF and OGG; convert MP3/AAC/M4A first. Defaults: 900-second duration, 500 MB file size and 1 GB decoded cap. Output paths normally resolve under ~/.phantom/output; PHANTOM_OUTPUT_DIR can select an existing directory. Keep analysis frame settings identical when comparing. Upstream documents PHANTOM_AUDIO_DIR for restricting input reads. Analysis local; assistant tool outputs may be shared according to provider settings. No installation or runtime test performed here.

[Upstream getting started](https://fadelab.net/docs/getting-started) | [Tool reference](https://fadelab.net/docs/tools-index) | [License](https://github.com/fadelabs/phantom/blob/main/LICENSE).
