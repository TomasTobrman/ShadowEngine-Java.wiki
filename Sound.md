# Shortcuts

- [Structure](#structure)
- [Getting a Sound](#getting-a-sound)
  - [loadSound](#loadsound)
- [Playing a Sound](#playing-a-sound)
  - [playSound](#playsound)

---

All sounds are saved into a byte array, and have to be WAV files.

You cannot use other file types, unless you provide the implementation yourself.

## Structure

```
┌─────────────────────────────────────┐ ─┐
│ sample_rate         : float(4bytes) │  │
├─────────────────────────────────────┤  │
│ sample_rate_in_bits : int(4bytes)   │  │
├─────────────────────────────────────┤  │
│ channels            : int(4bytes)   │  ├─ Header
├─────────────────────────────────────┤  │
│ Encoding            : bool(1byte)   │  │
├─────────────────────────────────────┤  │
│ is_big_endian       : bool(1byte)   │  │
├─────────────────────────────────────┤ ─┘
│ data                : byte[]        │ ─── Sound Data
└─────────────────────────────────────┘
```

---

# Getting a Sound

## loadSound
```java
loadSound(String path) : byte[]
```
Returns the audio data with its header in a byte array.

---

# Playing a Sound

## playSound
```java
playSound(byte[] sound) : void
```
Plays the sound data.