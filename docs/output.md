# Blend, Input, Output and monitoring

## Blend

**On the Mix plate, under Natural.** **Blend** is the fader Horn brought up "just enough". It sets how much of the excite path
(compressor, presence EQ and Warmth) reaches the mix, from −∞ (mute) to +6 dB. The default is
−12 dB.

Auto makeup gain keeps the excite path near unity, so Blend behaves like a real blend control.
Bring it up from the bottom until the source steps forward, then stop. Most presets sit between
−22 dB (mix bus) and −8 dB (rock vocal).

The **Excite** lamp shows whether this path reaches the output. It goes dark when Blend is at the
bottom and neither solo is on. The **Mix** lamp is lit while either path reaches the output.

## Power and section switches

The bat switch with the red lamp in the header is **Power**. Down bypasses the whole effect, and
the input passes through untouched. Hosts can bypass it too, and the switch follows.

The **Compressor** and **Presence EQ** sections have their own switches. Off takes that part out
of the sound, crossfaded over 20 ms so it doesn't click, and dims it. The knobs stay where they
are. Both switches are automatable and are saved in presets. To take a whole path out, turn
**Natural** or **Blend** to the bottom.

## Input and Output (Master plate)

| Control | Range | Default | What it does |
|---|---|---|---|
| **Input** | −20 to +20 dB | 0 dB | Trims the level into both paths, so it also sets how hard the compressor works. The IN meter reads after it. |
| **Output** | −24 to +12 dB | 0 dB | Trims the sum of both paths. A few presets use −1 to −2 dB to make up for the level the excite path adds. |

Factory presets leave **Input** where it is: it belongs to your source and interface, not to a
sound. User presets store it. Use it when a quiet recording barely reaches the threshold, or a hot
one squashes far more than the preset expects. The presets assume peaks around −6 to −3 dBFS.

## Excite Only and Warmth Only

Illuminated solo buttons that light red while on. Both tap the excite path **before Blend**, so you
hear it at full level while you set it up.

- **Excite Only** plays the whole excite path: compressor, EQ and Warmth.
- **Warmth Only** plays just the harmonics Warmth adds.

Switching one on switches the other off, like the solo buttons on a console. If host automation
turns both on, Warmth Only wins. The solos are monitoring, not sound: they are never stored in a
preset, switching one on doesn't light the edited dot, and loading a preset switches them off.

## Meters

- **IN / OUT:** LED ladders across the full panel width, showing peak level over −48 to 0 dBFS.
  A wider editor gets more, finer lamps (10 to 60). The lower 60 % are aqua, then amber, and the
  top 20 % red. Each row shows the louder side.
- **Gain Reduction:** see [Compressor](compressor.md).
