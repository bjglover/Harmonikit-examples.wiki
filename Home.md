![Harmonikit - main page](https://github.com/bjglover/Harmonikit-examples/blob/master/pics/Harmonikit%20Page%201.jpg?raw=true)

Here are some notes I put together after playing around with Harmonikit. It's meant as a general introduction, and is not necessarily complete or accurate.

Harmonikit uses [Additive synthesis](https://en.wikipedia.org/wiki/Additive_synthesis). At the top of the interface is a graph showing different harmonics which can be included by selecting from the row of buttons beneath. The choice of harmonics is the main factor in shaping the sound.

Instead of the common [ADSR](https://en.wikipedia.org/wiki/Synthesizer#Attack_Decay_Sustain_Release_.28ADSR.29_envelope) four-stage envlope, the "Master" section of Harmonikit offers a six-stage design, with an initial "Delay" stage before the note begins and a "Fade" stage before the release.

The tabs above the harmonics graph allow you to set these parameters individually for each harmonic. Different harmonics can come in at different times and levels, changing the timbre of the sound as it plays.

The "Res" section allows you to enable up to four points of resonance, each with a definable frequency, width and gain. The best way to explore these is to trigger a sustaining note and "sweep" the frequency control to find the band you want to boost before fine-tuning it. Freq sets the centre frequency for the effect, Width controls how broadly the surrounding range of frequencies is affected, and Gain controls the strength of the effect.

The "LFO" (Low Frequency Oscillator) section controls vibrato. "Rate" and "Freqscale" combine to set the speed, while "Depth" controls the strength of the effect. The "Ramp" control allows you to add an upward or downward drift over the duration of the note. 

The "Freq" section allows you to add a swoop to the pitch at the start of the note. For instance, you could drag "Init" to the right and "Freq" to the left. The note will start at a higher pitch set by "Init", glide down to a lower pitch set by "Freq", then climb back up to the actual note. The speed at which it glides between the three points is set by "Rate" and "Return".