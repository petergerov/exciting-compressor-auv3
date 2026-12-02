# Exciting Compressor (AUv3)

The 1963 parallel "exciting" compressor as one insert, an Audio Unit (AUv3) for iPhone and iPad.
A vocal at full dynamics, with a hard-compressed, brightly equalized copy blended in underneath.

**Website:** [petergerov.github.io/exciting-compressor-auv3](https://petergerov.github.io/exciting-compressor-auv3)
**App Store:** coming soon, as **Exciting Compressor AUv3**
**Support:** [GitHub Issues](https://github.com/petergerov/exciting-compressor-auv3/issues)
**Sister app:** [Gig Songbook](https://gigsongbook.com)

## The idea

In 1963, Motown engineer Lawrence Horn split the vocal across two console channels. One stayed
natural, at full level. The other was compressed as hard as it would go, given a big
high-frequency boost, and brought up just enough to add excitement and presence. Robert "Bob"
Dennis later described the technique and named it the *exciting compressor*.
[Read the story →](docs/story.md)

```
input ──┬───────────────────────────────────── × Natural ──┐
        │                                                  ├─(+)── × Output ──▶
        └─▶ compressor (hard) ─┬▶ presence EQ (big) ─(+)─ × Excite ──┘
                               └▶ warmth harmonics ─┘
```

## Sections

- [Natural](docs/natural.md): the dry path at full dynamics, on the Mix plate with Blend
- [Compressor](docs/compressor.md): threshold, ratio up to 30:1, attack, release, gain reduction
- [Presence EQ](docs/presence-eq.md): bell or high shelf, 400 Hz to 16 kHz, up to +24 dB
- [Warmth](docs/warmth.md): 2nd-harmonic thickness from the body of the voice
- [Blend, Input, Output and monitoring](docs/output.md): Blend, Input and Output, the power and section switches, the Excite Only and Warmth Only solos, and the meters

22 factory presets in five groups (Start, Vocals, Instruments, Drums, Mix & Speech), plus your own:
Save, Save As…, rename and delete. Zero latency.

**In hosts:** type `aufx`, subtype `ExCp`, manufacturer `Grov`. It is listed as
**Exciting Compressor** (Gerov) in GarageBand, Logic for iPad, AUM, Loopy Pro and other AUv3 hosts.
Open the app once to register it.

## Pricing

- **Free** download
- **7-day trial** from first launch, with no signup
- Then a one-time unlock, $2.99 in the U.S. No subscription.

## Demo audio

The app plays six demo loops through the effect. Each is an excerpt of a recording shared on
[ccMixter](https://ccmixter.org) under
[Creative Commons Attribution 3.0](https://creativecommons.org/licenses/by/3.0/). They are looped
and level-normalized, and otherwise unprocessed. The recordings are not endorsed by their authors.

| Loop | Work | Artist |
|---|---|---|
| Soul Vocal | [Light Me On Fire (pella)](https://ccmixter.org/files/admiralbob77/30047) | Admiral Bob |
| Gospel Vocal | [Wade in the Water](https://ccmixter.org/files/libraryowl/23234) (traditional) | libraryowl |
| Drums, Bass, Piano | [Hope is a Dangerous Thing](https://ccmixter.org/files/admiralbob77/57345) (stems) | Admiral Bob |
| Guitar | [Tell Somebody](https://ccmixter.org/files/admiralbob77/26995) (rhythm guitar stem) | Admiral Bob |

## Privacy

No accounts, no analytics, no tracking. See the [privacy policy](https://petergerov.github.io/exciting-compressor-auv3/privacy.html).

---

© 2026 Gerov. Exciting Compressor is an original effect. It is not affiliated with or endorsed by
Motown Records, Robert Dennis, the estate of Lawrence Horn, any recording artist, or any third-party
plug-in vendor.
