## MPE implementation

1. [Overview](#1-overview)  
2. [MPE Configuration Message](#2-mpe-configuration-message)  
3. [Behavior changes when sending MPE is on](#3-behavior-changes-when-sending-mpe-is-on)  

---

### 1. Overview

Up to two MPE zones can be configured on the Plinky:
- The lower zone maps to the left-most string when it has one channel, and grows upwards. The upper zone maps to the right-most string when it has one channel, and grows downwards
- Each string can only belong to one of the zones at any time, so the maximum combined MPE channels in both zones is eight
- By default, the lower zone is mapped to all eight strings and the upper zone is disabled

---

### 2. MPE Configuration Message

- Both MPE zones can be configured with MPE configuration messages (MCMs) as defined by the [MPE specification](https://midi.org/mpe-midi-polyphonic-expression)
- Setting up a zone with an MCM turns receiving MPE on
- Disabling a zone by MCM when the other zone is also disabled turns receiving MPE off

---

### 3. Behavior changes when sending MPE is on

- Sending MPE is off: Sliding your finger between pads sends a new note for every pad. This is reflected by the changing note names on the display
- Sending MPE is on: Sliding your finger between pads sends MPE pitchbend messages relative to the midi note of the first pad you sent. This is reflected by the note name on the display staying the same
