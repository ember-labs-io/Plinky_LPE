## NRPN implementation

1. [Setting parameter and modulation values through NRPN](#1-setting-parameter-and-modulation-values-through-nrpn)  
2. [NRPN Parameter ids](#2-nrpn-parameter-ids)  

---

### 1. Setting parameter and modulation values through NRPN

All parameter values and modulation depths can be set with 14 bit precision through NRPNs with the following values:
- The MSB defining what you want to set
- The LSB defining what parameter you want to set it on, by [Table 2](#2-nrpn-parameter-ids)
- The NRPN value defining the 14-bit value of what you want to set
    - For modulation depths and bipolar parameters, NRPN value 8192 means zero

**MSB options**
- 0: Set the value of the parameter on all strings
- 1 through 7: Set the modulation depth of the mod source to the parameter. (Env 2, Pressure, LFO A/B/X/Y, Random)
- 8 through 15: Set the value of the parameter on string 1 through 8. (Ignored if the parameter is not multi-timbral)

**NRPNs while receiving MPE is enabled**
- Active MPE manager channels apply NRPNs only to the channels in their zone
    - MSB 8 always refers to lowest string in the zone
    - Global parameters set by MSB 0 always apply to all strings
- Active MPE member channels only apply NRPNs with MSB 0
    - The value is only applied to the member channel's string
    - Global parameters always apply to all strings

**Relative value changes**
- Plinky supports data increment and decrement commands (CC 96 / 97)

---

### 2. NRPN Parameter ids

*Add row and column to get the parameter index*

| Section | | 0 | 1 | 2 | 3 | 4 | 5 |
|---------|-----|---|---|---|---|---|---|
| **Sound 1** | **0** | Shape | Distortion | Pitch | Octave | Glide | Interval |
| **Sound 2** | **6** | Noise | Resonance | Degree | Scale | Microtone | Column |
| **Envelope 1** | **12** | Sensitivity | Attack 1 | Decay 1 | Sustain 1 | Release 1 | Root |
| **Envelope 2** | **18** | Env 2 Level | Attack 2 | Decay 2 | Sustain 2 | Release 2 | - |
| **Delay** | **24** | Delay Send | Delay Time | Delay Ping Pong | Delay Wobble | Delay Feedback | Tempo |
| **Reverb** | **30** | Reverb Send | Reverb Time | Reverb Shimmer | Reverb Wobble | - | Swing |
| **Arp** | **36** | Arp Toggle | Arp Order | Arp Clock Div | Arp Chance | Arp Euclid Length | Arp Octaves |
| **Sequencer** | **42** | Latch Toggle | Seq Order | Seq Clock Div | Seq Chance | Seq Euclid Length | Gate Length |
| **Sampler 1** | **48** | Scrub | Grain Size | Play Speed | Timestretch | Sample ID | Pattern ID |
| **Sampler 2** | **54** | Scrub Jitter | Size Jitter | Speed Jitter | - | - | Step Offset |
| **LFO A** | **60** | LFO A CV Depth | LFO A Offset | LFO A Depth | LFO A Rate | LFO A Shape | LFO A Symmetry |
| **LFO B** | **66** | LFO B CV Depth | LFO B Offset | LFO B Depth | LFO B Rate | LFO B Shape | LFO B Symmetry |
| **LFO X** | **72** | LFO X CV Depth | LFO X Offset | LFO X Depth | LFO X Rate | LFO X Shape | LFO X Symmetry |
| **LFO Y** | **78** | LFO Y CV Depth | LFO Y Offset | LFO Y Depth | LFO Y Rate | LFO Y Shape | LFO Y Symmetry |
| **Mixer 1** | **84** | Synth Level | Synth Wet/Dry | HPF | - | - | - |
| **Mixer 2** | **90** | Input Level | In Wet/Dry | - | - | - | Mix Width |

