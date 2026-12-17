Pokémon Solar Light & Lunar Dark 1.0.1
mkxp-z for Nintendo Switch | Complete changelog, v1–v9
======================================================

Installing the latest patch
---------------------------
1. Back up your current Game.rgssad and save file (Game.rxdata).
2. Copy v9/Game.rgssad into the game folder beside Game.ini.
3. Merge v9/Fonts into the game's Fonts folder. If you already installed
   the eight v6 fonts, you can keep them.
4. Launch the game and check that you can save, restart and continue.

Each patch includes the previous script changes. Install one version only.
The older folders are for reference or rollback and retain earlier bugs.
To roll back, restore your backup or copy one older Game.rgssad into place.
This collection requires the original game and mkxp-z. It contains no
personal saves, crash logs or engine binaries. SHA256SUMS.txt lists file
checksums for checking copies.

What changed
------------
The patches adapt older Ruby scripts and Windows-specific features to
mkxp-z. The engine executable and original game assets were left unchanged.

v1 — Startup syntax error
-------------------------
Ruby stopped while parsing PSystem_Utilities, before the title screen.
Replaced the invalid byte range in the string-matching regular expression
with Unicode escapes for U+007F through U+009F.

v2 — Controls and crash reporting
---------------------------------
- Restored mkxp-z's native button presses, triggers, repeats and four- and
  eight-way directions. The game still updates its extra key states, but
  no longer relies on a Windows foreground-window check.
- The game's error reporter crashed while parsing mkxp-z's stack traces.
  Added a missing-value check and passed exceptions back to the engine so
  the log shows the original failure.

v3 — Intro images and missing temporary folder
----------------------------------------------
- Removed the image loader's dependency on the Windows TEMP directory
  and a Windows GIF conversion library.
- If the normal bitmap cache fails, the loader tries the image directly,
  adding .png to extensionless names. If that fails, it logs the path and
  uses a blank 32 x 32 bitmap. Animated GIF support may be limited.

v4 — Screen size, missing graphics and binary input
--------------------------------------------------
- Set the game's drawing area to its original 512 x 384 resolution, reset
  zoom and offsets, and hid the decorative border. mkxp-z handles scaling.
  A widescreen display may still have side bars.
- Added compatibility accessors for Thread.critical. Missing accessors had
  interrupted loading of title pictures, windowskins and menu graphics.
  These accessors do not recreate the old Ruby thread scheduler.
- Opened archived strings in binary mode and read numeric bytes from them.
  The item reader still crashed on Switch, so v5 replaced its byte loop.

v5 — New Game and item database
-------------------------------
The menu crashed when it tried to combine text characters as integers.
Replaced the legacy loop with direct reads of one, two or four bytes.
Multi-byte values use the game's little-endian order. All 608 item records
decoded locally with the old byte loop disabled.

v6 — Movement, fonts and other compatibility fixes
---------------------------------------------------
- Movement. Reduced the wait after a new direction from three frames to
  one, about 75 ms to 25 ms at 40 FPS. Spread the remaining tile distance
  across the original frame count to avoid a short final step. Normal
  walking still takes 10 frames per tile and running takes five. The game
  remains at 40 FPS. This cannot prevent every hardware frame drop.
- Fonts. Prefer Power Green and other installed game fonts, retain fallback
  choices, and skip the Windows font installer. The v6 ZIP includes the
  game's eight original TTF files. An engine-level Arial warning may still
  appear before the game scripts run.
- Storage. Replaced the removed Array.nitems method with a count of occupied
  slots for party limits, box capacity and storage displays.
- Text. Decode keyboard input from UTF-16LE into UTF-8. Check and remove
  UTF-8 byte order marks by byte position in message and compiler files.
- Audio. Read Ogg and MP3 header fields as numbers. Read and write sound
  samples as binary bytes. Ensure short sounds advance at least one byte
  per iteration to prevent an endless volume calculation.
- Temporary files. Use the current directory for temporary WAV files if
  TEMP is missing. Skip microphone recording when TEMP is unavailable.
- Screenshots and customization. Preserve mkxp-z's native snapshot method
  instead of using Windows screen capture. Update obsolete file-existence
  checks in character customization.

v7 — Pause menu
---------------
Opening the menu raised LocalJumpError when the Pokédex availability
check tried to return from a script that had already finished. Converted
the action and visibility callbacks for all nine entries to lambdas, so
each return exits only its own callback. Tested early and later game
menus, disabled saving, Safari Zone and Bug Contest conditions locally.

v8 — Save screen, shared data reader and save protection
--------------------------------------------------------
- The crash happened while choosing the trainer's text color, before the
  save was written. Ruby could not deserialize the archived trainer table.
  Added the getbyte method expected by Ruby's Marshal reader and updated
  line iteration. This also supports trainer rewards, battle AI and other
  systems that read serialized data from memory.
- Build all 15 save sections in memory before opening Game.rxdata for
  writing. If serialization fails, the existing file stays untouched.
  The section order and save format are unchanged.
- Check the byte count, flush the write and log exceptions. Restore the
  save counter and safe-save flag on failure. Keep the new-game overwrite
  warning active until saving succeeds.
- Skip empty character, autotile and tileset filenames. Blank slots now
  use placeholders without repeatedly trying to open files named .png.

v9 — Field moves and action-button crashes
-----------------------------------------
- The v8 log showed an unexpected return in the Surf check when the player
  pressed the action button on the map. The check runs even on dry land.
  The trace did not show whether the previous save had completed.
- Converted 35 callbacks from Ruby procs to lambdas so early returns exit
  the current callback safely. This includes checks and actions for field
  moves such as Surf, Dive, Waterfall, Cut, Fly and Chatter.
- Applied the same fix to affected map changes, map scene changes, wild
  Pokémon creation and wild battle completion. The v8 save format and
  save routine are unchanged.
