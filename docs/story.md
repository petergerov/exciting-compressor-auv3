# The story behind Exciting Compressor

## A voice that had to fight the band

Listen to a vocal record from the 1950s and the singer is right in your lap. Sinatra, Elvis and
Ricky Nelson sit far in front of the band, wrapped in reverb, while the music waits somewhere
behind them. In the early sixties, Motown turned that balance around. Motown was selling
excitement, and excitement was the rhythm: the groove the kids danced to. So the band came up and
the vocal came down to meet it.

That created a problem every engineer in the building knew. If the lyrics were going to survive at
that level, the vocal needed heavy compression so the quiet words wouldn't drown, and a big boost
around 5 kHz so it could cut. It worked, but at a cost. In Bob Dennis's words, it "took the life &
natural dynamics out of the vocal."

## Two channels, one voice

In 1963, Motown engineer **Lawrence Horn** tried something simple. He split the vocal across two
console channels.

- **The first channel stayed natural.** It got very little EQ and the reverb, and it ran at full
  level. That was the singer, every swell and whisper intact.
- **The second channel went through a compressor first.** Horn "compressed the h\*\*l out of it"
  and added "a ton of high-frequency equalization."
- **Then he blended them.** The natural channel carried the performance. The squashed, bright
  channel came up "just enough to add excitement and presence."

According to the article, nothing in the music ever stepped on the vocal again: you could hear
every syllable, and the voice still sounded like a person. The technique has a name today,
parallel compression, but at Motown it was simply how a vocal got through a busy record.

## The engineer who gave it a name

Robert "Bob" Dennis wrote it down decades later as *The Exciting Compressor*, number two in his
*Motown Engineering Series* (© 1997, 1999). The name was his. The idea, he believed, was Horn's.

Dennis also had a reason to write it down. In the seventies, the Aphex Aural Exciter and its
clones became the standard way to brighten a vocal by adding generated high end. He wasn't
impressed: to his ears it added excitement but destroyed the voice's natural character. When a
producer asked him for an exciter, he answered that he had something better, and says every client
he used it on was happy with the result.

He added notes that read like starting presets. Vocals like a ton of **5 to 8 kHz** on the
exciting channel, guitars **3 to 5 kHz**, and bass guitar **800 Hz to 1.5 kHz**. And he pointed out
that the trick works on far more than vocals.

## From a patch bay to a plug-in

At Motown the trick took a Y-cord at the patch bay and two console channels. In a DAW it usually
takes a duplicated track, a send, a compressor, an EQ, and some care to keep both paths aligned.
Exciting Compressor puts the whole setup on one insert.

- **Natural** is Horn's first channel: the dry signal at full dynamics, never compressed or
  delayed.
- **Excite** is his second channel: a compressor that goes to 30:1, then a presence EQ with up to
  +24 dB of bell or high-shelf boost.
- **Blend** is the fader he brought up "just enough."
- **The defaults are the 1963 vocal setup**, so a fresh instance already sounds like the article.
  The presets carry Dennis's frequency notes over to guitars, bass, drums, piano and full mixes.

A few things go beyond the original.

- **Auto makeup gain** keeps the hard-compressed path at a usable level, so Blend works like a real
  blend control.
- **Warmth** adds second-harmonic thickness from the body of the voice. It is the roundness a
  console channel driven hard would have added, with none of the fizz Dennis disliked in
  exciters.
- **Excite Only** and **Warmth Only** solo what you are adding, the way you'd solo a channel on
  a desk.
- **Zero latency.** Both paths stay sample-aligned, with nothing to compensate.

Reverb stays out, on purpose. Horn put it on the natural channel, and your DAW has better rooms
than any plug-in should duplicate.

## Credits

The technique is credited to Lawrence Horn (Motown, 1963). The name and the description come from
Robert Dennis, *Motown Engineering Series No. 2: The Exciting Compressor* (© 1997, 1999 Robert
Dennis). Quotations are short excerpts from that article. Exciting Compressor is an original
effect. It is not affiliated with or endorsed by Motown Records, Robert Dennis, or the estate of
Lawrence Horn.
