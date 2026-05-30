## Midi implementation

1. [Affecting pressure with the modwheele](#1-affecting-pressure-with-the-modwheel)  
2. [Midi Tuning Standard](#2-midi-tuning-standard)  
3. [Y/Z Midi Controller](#3-yz-midi-controller)  
4. [Channel Mode Messages](#4-channel-mode-messages)  
5. [Parameter CC Table](#5-parameter-cc-table)  
6. [CC Lookup Table](#6-cc-lookup-table)  

---

### 1. Affecting pressure with the modwheel

Plinky strings played by midi use the highest value of aftertouch and the modwheel value (CC1) for their pressure. This means you can affect the pressure even if your midi keyboard doesn't have aftertouch

---

### 2. Midi Tuning Standard

- Plinky holds one set of alternative pitches for midi notes 0 to 96, which can be activated in the [Settings Menu](references/settings_menu.md#enable-midi-tuning). The set is empty by default
- The alternative pitches can be set by any variant of the Midi Tuning Standard. The "real time" and "bank" parameters are ignored; any Midi Tuning Standard message is applied to the one set immediately

**How alternative pitches are used**
- For physical touches and CV in, Plinky finds the closest midi note to the pitch that would normally be played. For midi touches, Plinky uses the midi note
- If an alternative pitch is set for that midi note, Plinky plays that pitch instead
- If CV Quantize is off, CV touches don't use alternative pitches

---

### 3. Y/Z Midi Controller

- If [Y/Z Controller](references/settings_menu.md#filter-2) mode is on, Plinky sends out the position (Y) and pressure (Z) values of each string as CC 32-39 (position) and CC 40-47 (pressure)
- These values come directly from the touchplate an are unaffected by any parameters

---

### 4. Channel Mode Messages

| CC number |  Message | CC value |Result |
|-|-|-|-|
| 120 | All Sound Off | Ignored | Lifts sustain and sostenuto, ends midi note and silences the voice for each string played by midi |
| 121 | Reset All Controllers | Ignored | Resets mod wheel, sustain, sostenuto, pitchbend, aftertouch, NRPN number, RPN number for all midi channels |
| 122 | Local Control | 0-63: Off<br>64-127: On | Sets the [Local Control](references/settings_menu.md#enable-local-control) setting |
| 123 | All Notes Off | Ignored | Fakes a Note Off message to all playing midi touches |
| 124-127 | Mode | N/A | *Not implemented. Plinky is always in Mode 3: Omni Mode off, Poly Mode on* |

---

### 5. Parameter CC Table
:::table[rows]
| Section | Parameter | CC | | Section | Parameter | CC | | Section | Parameter | CC |
|---------|-----|-----|-|---------|-----|-----|-|---------|-----|-----|
| **General** | Pattern ID<br>Sample ID<br>Latch Toggle<br>HPF<br>Synth Level<br>Input Level<br>Synth Wet/Dry<br>in Wet/Dry | 83<br>82<br>69<br>31<br>7<br>89<br>8<br>90 | | **Sound** | Shape<br>Noise<br>Distortion<br>Resonance<br>Pitch<br>Glide<br>Interval | 13<br>2<br>4<br>71<br>9<br>5<br>14 | | **Sampler** | Scrub<br>Scrub Jitter<br>Grain Size<br>Size Jitter<br>Play Speed<br>Speed Jitter<br>Timestretch | 15<br>116<br>16<br>117<br>17<br>118<br>18 |
| **Env 1** | Sensitivity<br>Attack 1<br>Decay 1<br>Sustain 1<br>Release 1 | 3<br>73<br>75<br>74<br>72 | | **Arp** | Arp Toggle<br>Arp Order<br>Arp Clock Div<br>Arp Chance<br>Arp Euclid Length<br>Arp Octaves | 102<br>103<br>104<br>105<br>106<br>107 | | **Delay** | Delay Send<br>Delay Time<br>Delay Ping Pong<br>Delay Wobble<br>Delay Feedback | 94<br>12<br>112<br>113<br>95 |
| **Env 2** | Env 2 Level<br>Attack 2<br>Decay 2<br>Sustain 2<br>Release 2 | 19<br>20<br>21<br>22<br>23 | | **Seq** | Seq Order<br>Seq Clock Div<br>Seq Chance<br>Seq Euclid Length<br>Gate Length<br>Step Offset | 108<br>109<br>110<br>111<br>11<br>85 | | **Reverb** | Reverb Send<br>Reverb Time<br>Reverb Shimmer<br>Reverb Wobble | 91<br>92<br>93<br>114 |
| **LFO A** | LFO A Rate<br>LFO A Depth<br>LFO A Offset | 24<br>25<br>26 | | **LFO X** | LFO X Rate<br>LFO X Depth<br>LFO X Offset | 76<br>77<br>78 | | | | |
| **LFO B** | LFO B Rate<br>LFO B Depth<br>LFO B Offset | 27<br>28<br>29 | | **LFO Y** | LFO Y Rate<br>LFO Y Depth<br>LFO Y Offset | 79<br>80<br>81 | | | | |
:::table
---

### 6. CC Lookup Table

*Add row and column numbers to get the CC number*

|     | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|-----|---|---|---|---|---|---|---|---|
| **0** | - | *[Mod Wheel]* | Noise | Sensitivity | Distortion | Glide | *[Data MSB]* | Synth Level |
| **8** | Synth Wet/Dry | Pitch | - | Gate Length | Delay Time | Shape | Interval | Scrub |
| **16** | Grain Size | Play Speed | Timestretch | Env 2 Level | Attack 2 | Decay 2 | Sustain 2 | Release 2 |
| **24** | LFO A Rate | LFO A Depth | LFO A Offset | LFO B Rate | LFO B Depth | LFO B Offset | - | HPF |
| **32-63** | - | - | *[Reserved* | *for* | *CC14* | *LSB]* | - | - |
| **64** | *[Sustain]* | - | *[Sostenuto]* | - | - | Latch Toggle | - | Resonance |
| **72** | Release 1 | Attack 1 | Sustain 1 | Decay 1 | LFO X Rate | LFO X Depth | LFO X Offset | LFO Y Rate |
| **80** | LFO Y Depth | LFO Y Offset | Sample ID | Pattern ID | - | Step Offset | - | - |
| **88** | - | Input Level | in Wet/Dry | Reverb Send | Reverb Time | Reverb Shimmer | Delay Send | Delay Feedback |
| **96** | *[Data Increment]* | *[Data Decrement]* | *[NRPN LSB]* | *[NRPN MSB]* | *[RPN LSB]* | *[RPN MSB]* | Arp Toggle | Arp Order |
| **104** | Arp Clock Div | Arp Chance | Arp Euclid Length | Arp Octaves | Seq Order | Seq Clock Div | Seq Chance | Seq Euclid Length |
| **112** | Delay Ping Pong | Delay Wobble | Reverb Wobble | - | Scrub Jitter | Size Jitter | Speed Jitter | - |
| **120** | *[All Sound Off]* | *[Reset All Ctrl]* | *[Local Control]* | *[All Notes Off]* | *[Omni Mode Off]* | *[Omni Mode On]* | *[Mono Mode On]* | *[Poly Mode On]* |

