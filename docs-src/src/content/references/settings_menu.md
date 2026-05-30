## Settings Menu

1. [Overview](#1-overview)  
2. [System Settings](#2-system-settings)  
3. [Midi in Settings](#3-midi-in-settings)  
4. [Midi out Settings](#4-midi-out-settings)  
5. [MPE Settings](#5-mpe-settings)  
6. [CV Settings](#6-cv-settings)  
7. [Debug Settings](#7-debug-settings)  
8. [Menu Actions](#8-menu-actions)  

---

### 1. Overview

:::table[content-fixed rows]
| Section | Settings |  |  |  |  |  |  |
|-|-|-|-|-|-|-|-|
| [**System**](#2-system-settings) | [Global Pad Layout](#global-pad-layout) | [Accelerometer Sensitivity](#accelerometer-sensitivity) | [Encoder Direction](#encoder-direction) | [A4 Ref Pitch](#a4-reference-pitch) | [Midi Tuning](#enable-midi-tuning) | [Local Control](#enable-local-control) | |
| [**Midi in**](#3-midi-in-settings) | [Channel / MPE](#in-channel) | [Vel/Pres Balance](#velocity--pressure-in-balance) | [Aftertouch Type](#aftertouch-in-type) | [Bend Range](#channel-bend-range) | [Map To Scale](#map-to-scale) | [Clock Mult](#clock-multiplier) | [Filter](#filter) |
| [**Midi out**](#4-midi-out-settings) | [Channel / MPE](#out-channel) | [Vel/Pres Balance](#velocity--pressure-out-balance) | [Aftertouch Type](#aftertouch-out-type) | [TRS](#enable-trs-out) | [Soft Thru](#enable-soft-thru) | [Filter 1](#filter-1) | [Filter 2](#filter-2) |
| [**MPE**](#5-mpe-settings) | [Lower Channels](#lower-zone-channel-count) | [Upper Channels](#upper-zone-channel-count) | [In Bend Range](#voice-bend-range-in) | [Out Bend Range](#voice-bend-range-out) | [Fine Tuning](#mpe-fine-tuning) | | |
| [**CV**](#6-cv-settings) | [CV In Quantization](#cv-in-quantization) | [Gate In Type](#gate-in-pressuregate) | [In PPQN](#clock-in-ppqn) | [Out PPQN](#clock-out-ppqn) | [Pitch Format](#pitch-out-format) | | |
| [**Debug**](#7-debug-settings) | [Stability Frames](#stability-frames) | [Stable Position Range](#stable-position-range) | | | | | |
| [**Actions**](#8-menu-actions) | [Reboot](#reboot) | [Touch Calib](#touch-calib) | [CV Calib](#cv-calib) | [Push Preset](#push-preset) | [OG Presets](#og-presets) | [Midi Panic](#midi-panic) | [System Reset](#system-reset) |
:::table

- Open the Settings Menu by holding :FN_SHIFT_A / :FN_SHIFT_B and pressing :P_SETTINGS1
- Press the encoder to switch between switching the selected setting and editing the selected setting's value
- Press any pad with a lit led to select a setting

---

### 2. System Settings

#### Global Pad Layout

When set to *Global*, the :P_ROOT, :P_OCT, :P_SCALE and :P_COLUMN parameters are stored system-wide and persist between preset changes, keeping the playing surface fixed when the timbre changes.

#### Accelerometer Sensitivity

Scales how strongly the X/Y accelerometers affect the X/Y lfos. Set to 0 to turn them off entirely

#### Encoder Direction

Flips the rotation of the encoder, in case a different type of encoder was installed

#### A4 Reference Pitch

Sets the pitch of A4 / midi note 69. Changing this also affects the alternate pitches of the [Midi Tuning Standard](references/midi_implementation.md#2-midi-tuning-standard)

#### Enable Midi Tuning

Applies the alternate pitches of the Midi Tuning Standard

#### Enable Local Control

Makes the synth ignore the touchplate when off. [Y/Z Controller Mode](references/midi_implementation.md#3-yz-midi-controller) still works.

---

### 3. Midi in Settings

#### In Channel / MPE

Sets the channel Plinky receives midi on. Choose *MPE* to enable MPE input

#### Velocity / Pressure In Balance (in %)

Defines how much midi velocity and aftertouch affect Plinky's internal pressure

- 100/0 maps the velocity to Plinky's full pressure range, while ignoring aftertouch. Useful when your midi keyboard does not send aftertouch
- 1/99 gives aftertouch the widest range of expression
- 50/50 gives classic Plinky behavior: both the velocity and aftertouch affect 50% of the pressure

#### Aftertouch In Type

Sets the type of aftertouch Plinky responds to. *Off* for none, *Mono* for channel aftertouch, *Poly* for poly aftertouch

#### Channel Pitchbend Range

Sets the range of channel pitchbend (pitchbend wheel) in semitones

#### Map To Scale

Sets whether received Note On messages map to the set :P_ROOT and :P_SCALE

- *Off*: Plinky uses the pitch of the midi note, plus the pitchbend offset
- *Note*: Plinky uses the scale pitch closest to the pitch of the midi note, plus the pitchbend offset
- *Pitch*: Plinky combines the pitch of the midi note and the pitchbend and emulates a pad press at that position

*[Under consideration for change]*

#### Clock Multiplier

Allows dividing or multiplying the incoming midi clock

#### Filter
| | | |
|-|-|-|
|:I_TEMPO | Clock | Enables receiving midi clock |
|:I_PLAY | Sync | Enables receiving midi transport (start/stop/continue) |
|:I_KNOB | CC | Enables receiving CCs to set Plinky parameters |
|:I_CC14 | CC14 | Enables receiving CCs to set Plinky parameters, of which CCs under CC64 are interpreted as 14bit values |

---

### 4. Midi out Settings

#### Out Channel / MPE

Sets the channel Plinky sends midi on. Choose *MPE* to enable MPE output

#### Velocity / Pressure Out Balance (in %)

Like Velocity / Pressure In Balance, except it defines how the internal Plinky pressure is split up into outgoing velocity and aftertouch. Set this to the same value as Velocity / Pressure In Balance if you want the midi output values to resemble the midi values Plinky received.

#### Aftertouch Out Type

Defines whether Plinky sends no aftertouch ("Off"), sends the max pressure over channel aftertouch ("Mono"), or sends per-string pressure over poly aftertouch ("Poly")

Sets the type of aftertouch Plinky sends. *Off* for none, *Mono* for the maximum string pressure as channel aftertouch, *Poly* for per-string pressure as poly aftertouch

#### Enable TRS Out

Defines whether Plinky sends midi over TRS or not. Turning this off removes a bottleneck from the midi pipeline, giving USB midi out more bandwidth.

#### Enable Soft Thru

Endables forwarding midi messages that Plinky doesn't consume

#### Filter 1
| | | |
|-|-|-|
| :I_TEMPO | Clock | Enables sending Midi clock |
| :I_PLAY | Sync | Enbables sending Midi transport (start/stop/continue) |
| :I_KNOB | CC | Enables sending Plinky parameters as CCs |
| :I_NRPN | NRPN | Enables sending Plinky parameters as NRPNs |

#### Filter 2
| | | |
|-|-|-|
| :I_ALFO | LFO out | Enables sending LFO values on CC 48-51 |
| :I_YZ | Y/Z Controller | Enables sending touch data on CC 32-39 (position) and 40-47 (pressure) |

---

### 5. MPE Settings

#### Lower Zone Channel Count

Sets the number of channels in the lower mpe zone

#### Upper Zone Channel Count

Sets the number of channels in the upper mpe zone

#### Voice Bend Range In

Sets the range of the MPE per-voice input pitchbend in semitones

#### Voice Bend Range Out

Sets the range of the MPE per-voice output pitchbend in semitones

#### MPE Out Fine Tuning

Sets whether outgoing MPE pitchbend messages are affected by :P_PITCH and :P_GLIDE. When this is on, the outgoing MPE pitches will be identical to what Plinky plays.

---

### 6. CV Settings

#### CV In Quantization

*[under consideration]*

#### Gate In Type

Defines whether the incoming CV Gate voltage is processed as a binary gate or a continuous pressure value

#### Clock In PPQN

Defines the pulses per quarter note of the incoming clock

#### Clock Out PPQN

Defines the pulses per quarter note of the outgoing clock

#### Pitch Out Format

Sets Volt/Octave or Hz/Volt

---

### 7. Debug Settings

#### Stability Frames

Temporary setting. Affects touch sensitivity

#### Stable Position Range

Temporary setting. Affects touch sensitivity

---

### 8. Menu Actions

Hold down the encoder to trigger an action

#### Reboot

Reboots Plinky

#### Touch Calib

Starts the touch calibration process

#### CV Calib

Starts the CV calibration process

#### Push Preset

Sends all parameters of the current preset over midi. Uses NRPN if selected in [Midi Out Filter 1](#filter-1)

#### OG Presets

Reverts system settings and all presets on Plinky to be compatible with the OG firmware

#### Midi Panic

Clears all touches on the Plinky and sends out a Midi Panic message

#### System Reset

- Sets all system settings to default values
- Sets the global layout parameters to default values
- Sets all multi-timbral parameters to [global editing mode](release-notes/v0-5-0.md#2-multi-timbral-parameters)
- Clears saved [midi tuning](references/midi_implementation.md#2-midi-tuning-standard) data
