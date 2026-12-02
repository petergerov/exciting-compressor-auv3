# Warmth

Warmth makes a voice rounder. It adds low-order harmonics, mostly the 2nd, to the excite path. They
are generated from the body of the voice, so they don't add fizz or sibilance. That fizz is what
Bob Dennis disliked in the 1970s exciter boxes.

## Signal path

1. Takes the **compressed** signal, so the amount stays the same whether the singer is quiet or loud.
2. Keeps only the body of the voice, **90 to 500 Hz**.
3. Generates its **2nd harmonic**, one octave up.
4. Keeps what lands between **90 Hz and 2 kHz**.
5. Mixes that into the excite path alongside the presence EQ.

Harmonics an octave above the note blend in as thickness rather than distortion. They also help a
voice sound full on small speakers that can't reproduce its fundamentals. Everything Warmth makes
stays below 2 kHz, far from where aliasing starts, so it needs no oversampling and adds no latency.

## Controls

| Control | Range | Default | What it does |
|---|---|---|---|
| **Warmth** | 0 to 100 % | 0 % (off) | At 100 % the harmonics are as loud as the band they come from. **Blend** then sets how much of the whole excite path reaches the mix. |

## Setting it

1. Turn on **Warmth Only** to hear just the harmonics. It is silent at 0 %. This also tells you
   whether the recording has enough low-mid content to work with.
2. Switch to **Excite Only** and raise Warmth until the voice sounds thicker but not fuzzy, often
   30 to 60 %. Setting Boost to 0 dB for a moment makes the change easier to hear.
3. Switch both off and set **Blend**.

Warmth can't create low end the recording doesn't have. If the track was high-passed above about
150 Hz, or the recording is thin, Warmth has little to work with. Presets: **Round Lead Vocal**
(45 %), **Thin Vocal Fix** (70 %), **Snare Fatten** (50 %), **Bass Definition** (40 %).
