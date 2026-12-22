# Vortex Tracker II source code.

Program "Vortex Tracker II"
Version 1.1 for Windows
(mod by rio rattenrudel)

(c)2000-2026 S.V.Bulba
Author Sergey Bulba  
E-mail: `<svbulba[at]gmail[dot]com>`  
Support page: http://ay.strangled.net/  

Compilers used for corresponding versions:
```
Win32: Lazarus 4.8, FPC 3.2.2, x86_64-win64-win32/win64 (cross-i386-win32)
Win64: Lazarus 4.8, FPC 3.2.2, x86_64-win64-win32/win64
```

## v1.1 (mod by rio rattenrudel)

This modified version is based on **Vortex Tracker II v1.0 (fix)** by Sergey Bulba & Roman Sherbakov, which was released by Sergey Bulba in 2026. This release introduces live pattern recording, improved workflow hotkeys, and important audio and MIDI stability fixes:

1. **Fixed: 32-bit MIDI IN Device Selection**
   - Replaced unreliable `midiInGetID` lookups on x86 builds to ensure consistent MIDI input device detection.

2. **Feature: Live Pattern Recording (`Ctrl+Space`)**
   - Records incoming MIDI notes directly into the active pattern during playback using the currently selected sample (from the Sample tab).
   - Automatically inserts the sample number only if no previous sample is already active earlier in the channel, preserving existing track instrumentation.
   - Added a dedicated **REC** toolbar button, menu entry, and default shortcut (`Ctrl+Space`), with a red highlight bar indicating active recording mode.
   - Added `SessionLowLatencyActive` to keep audio buffers in low-latency mode (`3 × 20 ms`) once recording has been toggled in a session, preventing audio crackling when switching modes.

3. **Feature: Clear Track/Channel Column**
   - Added a new hotkey in the pattern tracks editor to quickly clear an entire track/channel column.

4. **Feature: Record MIDI Note-Off as Release (`R--`)**
   - Added a toolbar toggle (`R`) to record incoming MIDI Note-Off events as `R--` (note release) commands in the pattern.

5. **Fixed: Restore WaveOut Volume After AYMID Usage**
   - Automatically restores the Windows WaveOut volume on startup if the shared configuration indicates that AYMID hardware output mode was previously active.

## AYMID Support

Contains the AYMID console + protocol for transferring song data in real time via midi 1.0, which is supported, for example, by Twisted Electrons' AY3 hardware device from version 4 onwards.

## History

The Vortex Tracker II idea is based on the Vortex Tracker. I and Roman
Scherbakov have started Vortex Tracker project at summer 2000, and the work was
stopped at autumn 2000 in not finished state. At August 2002 I decided to
restart work alone with new name Vortex Tracker II.

## What is it?

Vortex Tracker II is a complete music editor for creating and editing music for
AY-3-8910, AY-3-8912 or YM2149F sound chips. Sound output is realized by sound
chips emulation through standard Windows digital sound devices, so, real sound
chips are not required. Vortex Tracker II uses standard Win32 functions and does
not require any additional libraries.

## Distribution

Vortex Tracker II is free program. There are two kind of original distribution:
binary (VT.exe with documentation) and sources (source files as Lazarus project
with documentation). You can use and distribute sources freely, simply credit me
somewhere in your projects, where you include all or part of the sources and
(or) my algorithms.

Sergey Bulba

24 of August 2002 - 26 of August 2026
v1.1 modifications by rio rattenrudel (21 of December 2026)