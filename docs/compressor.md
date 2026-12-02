# Compressor

The compressor works only on the excite path, the copy that gets blended in underneath. Its job is
the one Horn gave it: "compressed the h\*\*l out of it". The quiet syllables come up to meet the
loud ones, so the added presence is always there and never jumps out on a peak.

## Controls

| Control | Range | Default | What it does |
|---|---|---|---|
| **Threshold** | −60 to 0 dB | −35 dB | Where gain reduction starts. Lower means more of the signal is squashed. |
| **Ratio** | 1:1 to 30:1 | 20:1 | How hard it squashes above the threshold. 20:1 and up acts like a limiter. |
| **Attack** | 0.1 to 100 ms | 2 ms | How fast it clamps down. Fast catches consonants. Slower lets the front of each note through. |
| **Release** | 10 ms to 2 s | 150 ms | How fast it lets go. Longer is smoother between phrases. Shorter is denser and pumps more. |
| **Switch** | On / Off | On | Off sends the excite path through uncompressed. The detector keeps running, so switching back on picks up mid-phrase. |

It has a 6 dB soft knee and a stereo-linked detector, so the stereo image doesn't wander. **Auto
makeup gain** brings a −18 dBFS signal back to unity, so turning the threshold down doesn't make
the excite path quieter and **Blend** stays a true blend control.

**Gain Reduction** under the knobs fills from right to left, scaled 0 to 30 dB. The scale is
stretched so the first few dB are easy to see. The Motown vocal setting usually sits at 10 to 20 dB.

## How to use it

- **Vocals:** start from **Motown Lead Vocal** (−35 dB, 20:1, 2 ms, 150 ms) and aim for 10 to 20 dB
  of gain reduction on the loud lines.
- **Ballads:** a longer release (300 to 400 ms) stops the squashed path from breathing between
  phrases. See **Breathy Ballad**.
- **Drums:** the fastest attack (0.3 to 0.5 ms) flattens the hit in the excite path, while the
  natural path keeps the transient. See **Snare Fatten** and **Drum Bus Smash**.
- **Piano and mixes:** gentler ratios (4:1 to 8:1) and slower attacks keep things natural. See
  **Piano Forward** and **Mix Bus Sheen**.
