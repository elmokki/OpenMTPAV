# OpenMTPAV

A single-page editor for the **MOTU MIDI Timepiece AV** (MTP AV), used as a standalone 8×8 MIDI router. It configures the device with SysEx over an ordinary MIDI cable, using Web MIDI. No server, no dependencies, no MOTU drivers.

Unofficial project, not affiliated with or endorsed by MOTU. **Use at your own risk.**

## Features

- 8×8 patchbay
- Per-output MIDI channel filter
- Channel remap for inputs and outputs
- Names for inputs and outputs, with a warning for possible MIDI loops
- Presets, export to and import from a file
- Save and load the device's 8 Base Setups

## Usage

1. Connect a MIDI output of your computer's MIDI interface to **MIDI IN 1** of the MTP AV.
2. Open `mtpav.html` in a browser with Web MIDI and SysEx support, and allow MIDI access.
3. Pick the MIDI port.

Developed with Brave on Linux and a Focusrite Scarlett 18i8. A port whose name contains "Scarlett" or "18i8" is picked automatically; otherwise choose yours once.

## Limitations

- The view shows what was last sent from the page. There is no known command for reading settings from the device.
- Sending a patch **overwrites the front panel "Route by channel" settings** of that input. The SysEx message for per-channel routing is unknown.
- Only ports 1–8 are handled; the computer, ADAT and network ports are not.
- Settings are kept in the browser's local storage. Export them if you care about them.

## Protocol notes

Based on the unofficial SysEx list by Adriano Ficarelli Jr. at [adrstudio.com](https://adrstudio.com/timepiece.php). The notes below were checked on an MTP AV without USB (parallel/serial model). Ports and channels in messages count from `00`.

| Message | Function |
|---|---|
| `F0 00 00 33 02 0A in m1 m2 m3 F7` | route an input to outputs |
| `F0 00 00 33 02 04 in <16 bytes> F7` | input channel remap |
| `F0 00 00 33 02 05 out <16 bytes> F7` | output channel remap |
| `F0 00 00 33 02 06 in <16 bytes> F7` | input channel mute |
| `F0 00 00 33 02 07 out <16 bytes> F7` | output channel mute |
| `F0 00 00 33 07 20 00 00 n 00 <12 ASCII> F7` | name and save Base Setup `n` (1–8) |
| `F0 00 00 33 07 22 00 00 n F7` | select Base Setup `n` |

- Routing: `m1` is outputs 1–7 as bits `40 20 10 08 04 02 01`, `m2` `40` is output 8, `m3` `10` is the computer port. One message replaces the whole row for that input.
- Mute byte `7F` blocks notes, both aftertouch types, control change, program change and pitch bend on a channel. `03` blocks notes.
- Processing order: **input remap → output mute → output remap**.
- Mutes and remaps survive a routing message.
- Eight routing messages sent back to back are accepted.
- A saved Base Setup survives a power cycle.
- The device answers a universal identity request (`F0 7E 7F 06 01 F7`).

### Not verified

Mute and remap on ports 2–8, mute bytes other than `03` and `7F`, and save slots other than 5 were not tested by script.
