# Changes of the Hungarian edition

**English** | [Magyar](CHANGELOG-fork.hu.md)

Changes of this fork on top of ZEsarUX 13.1 (the development version of the
upstream `main` branch; v13.1-B1-hu.1 is based on 13.1 Beta 1). The changes of ZEsarUX itself are in
[src/Changelog](src/Changelog) (in Hungarian: [src/Changelog_hu](src/Changelog_hu)).

## Unreleased

### Build

- **Optimised Windows build** (`-O2`): the package used to be built without
  optimisation, and the Next emulation did not reach 50 FPS on a slow machine
  (36–42 vs. 50 FPS in the measurement).

### Virtual keyboard

- **ZX Spectrum Next keyboard drawn again**: a drawing instead of the photo,
  after the real keyboard of the Next (the words above the keys, the two
  word keys such as NEW/STOP, the block graphics, BLACK in its box), at the
  same size and with the keys at the same places. Made by
  `tools/keyboards/next.py`.
- **PNG keyboard pictures**: the program first looks for the `.png` picture
  (with the same name) in the `keyboards` folder, and only if there is none
  for the `.bmp`. The PNG is read by our own code with the miniz library
  already in the program; palette, grey, RGB and RGBA PNGs all work (8 bit,
  at most 256 colours).
- The pictures drawn again (the common machines, CPC 464 and Next) are
  stored **at one and a half times the resolution**, as PNG: 1620 pixels wide
  (the CPC 1920), three times the original picture of the machine. So 150% is
  sharp too (one pixel of two), and the larger sizes stay sharp. With these
  pictures the `keyboards` folder is about 6 MB smaller.
- **Two new sizes: 250% and 300%** in the Help menu and with a double click on
  the title (100 → 125 → 150 → 175 → 200 → 250 → 300 → 100%). At 300% the
  pictures drawn again are shown pixel by pixel. The double click skips a
  size that does not fit on the screen and goes to 100%.
- **All keyboard pictures are PNG**: the pictures of the other machines too
  (lossless, the colours and the order of the palette unchanged). The
  `keyboards` folder went from 20 MB to 6.8 MB. New BMP pictures from upstream
  still work.
- Fixed: the yellow highlight of a key sometimes stayed in the virtual
  keyboard window until the mouse came back to it. It now goes away when the
  mouse leaves the window, and when the window goes to the background or is
  closed.

### Mouse

- **A click inside the machine picture does not open the main menu** (neither
  the left nor the right button). A click on the desktop, the top bar or the
  buttons, and F5, still open it. Until now a click inside the picture opened
  it too, unless the Kempston mouse or the lightgun was on.

### Speed

- **Moving windows no longer stalls the emulation** (SDL2): while dragging,
  the window stays in place and only an outline follows the mouse (the title
  bar shows the target position); the window moves when the button is
  released. The outline is drawn by the video card over the finished picture.
  Until now every mouse step redrew all windows, and even with the mouse still
  the whole contents of the dragged window were redrawn every frame: with the
  Next, ZX Desktop and a large window (virtual keyboard) speed dropped to
  24–33 fps; now it stays at 50. With `--no-window-drag-outline` the window
  is redrawn while dragged, as before, but that is faster too: only the
  affected area is redrawn, and updating the title bar no longer redraws the
  window contents.

- **Faster Windows build (LTO):** the compiler optimizes the whole program at
  once, so it can inline the many small functions called on every
  instruction. Viktor's measurement on Windows: the 28 MHz Next uses about 20%
  less CPU (about 39% of one core instead of about 49%).

- **Only the changed part of the picture goes to the video card** (SDL2):
  until now the whole window picture was uploaded every frame (8 MB with the
  ZX Desktop at Full HD); now only the changed 32×32 pixel tiles (about 1 MB
  on the Next with the ZX Desktop). The gain on Windows is small (about
  0.3 ms per frame), as the video card takes the picture quickly. Can be
  disabled with `--sdl-full-texture-upload`.

- **The text of the bottom status bar no longer disappears** when the menu is
  opened or after a window is moved. (Since the speed-ups the picture is not
  fully redrawn when the menu opens, and after the status bar was cleared its
  text only reappeared where it changed.)

### Sound

- **The pitch no longer slides** (high quality sound): the speed adjustment
  that keeps the sound buffer level could pull up to ±2% and reacted within
  1–2 seconds. After a system hiccup (a few dropped frames on Windows) the
  sound could therefore play up to 1.4% (about a quarter of a semitone) lower
  for 10–20 seconds, sliding audibly up and down. Now it is at most ±0.5%
  (about 9 cents) and changes slowly: a slow part follows the constant
  difference between the emulator's and the sound card's clocks, a small one
  (±0.2%) the momentary fluctuation; the buffer level is averaged over about
  4 seconds, and there is no adjustment within ±10% of the target.

### ZX Spectrum Next

- **The Next CTC no longer falls behind because of interrupts**: the CTC
  did not get the time taken to accept an interrupt (pushing the return
  address, reading the vector), so with many interrupts it ran slow.
  NXModPlayer (about 35,000 interrupts a second) played 2.3% slower and
  lower than in JNEXT. Now the CTC runs exactly from 28 MHz.
- **Next NextRegs read back like on the real machine** (after the VHDL
  and JNEXT, compared with a write/readback test): NR 0x03 bit 7 is the
  9-bit palette write phase (not the written bit), NR 0x09 bit 3 reads 0 and
  the scanline weight takes effect at the start of a frame, NR 0x22 bits
  6–3 read 0 and bit 7 (INT) is read-only, NR 0xC0 bit 4 reads 0, NR 0xCA
  (UART interrupts) reads 0; NR 0x06 bit 2 and NR 0x0A bits 7–5 can only be
  written in config mode; bits that do not exist are not stored (0x0B,
  0x12/0x13 – so the Layer 2 bank can no longer point above 2 MB –, 0x2F,
  0x4C, 0x68, 0x6A, 0x6E/0x6F, 0x70, 0x71, 0x85, 0x89, 0x8A, 0x8F, 0xC4,
  0xC6, 0xCC, 0xCE, 0xD8). After a reset 0x7F and 0x82–0x89 get the real
  machine's defaults.
- **Next NR 0x64 (copper vertical line offset) works**: at the first
  display line the line counter starts from the value of NR 0x64, and NR
  0x1E/0x1F reads, the line interrupt and the copper WAIT use it (as on the
  real machine). NR 0x64 used to have no effect.
- **The Next also runs at 60 Hz** (NR 0x05 bit 2, the firmware's
  `50_60hz` setting): the Next used to run 50 Hz frames of 312/311 lines
  even when set to 60 Hz, so programs and music were about 20% slower on a
  machine set to 60 Hz. Now, like the real machine, it switches at the
  start of a frame: 264 lines (8 blanked, 32 border, 192 display, 32
  border); the line counter and the line interrupt follow it; Pentagon
  timing is always 50 Hz. The picture stays where it is at 50 Hz; the 24
  border lines missing at 60 Hz above and below are filled with the nearest
  border line, so there is no black band. Switching to another machine
  brings back the user's own 50/60 Hz setting.
- **The Next CPU runs at 3.5 MHz in real time**: the frame length is that
  of the real machine (VGA 0, 28 MHz clock): 20,259 µs at 50 Hz and
  17,198 µs at 60 Hz with +3 timing. ZEsarUX used a fixed 20 ms frame, so
  tones were slightly off (after the timing fix they would have been 1.3%
  higher, 3.2% at 60 Hz).
- **Sound no longer goes silent after the audio driver restarts** (SDL2,
  high quality sound): if the driver was restarted while running (e.g.
  when the Next timing changes or the emulation speed is set) during
  silence, the audio device stayed paused.
- **Next display timing follows NR 0x03** (48K, 128K/+2, +2A/+3, Pentagon):
  ZEsarUX used to change the timing only at 3.5 MHz, and every turbo change
  restored the 48K one, so under NextZXOS (which sets it at 28 MHz) the Next
  always ran with 224 T lines and 312-line frames instead of the +3's 228 T
  and 311 lines (the line counter measured 2 lines more than a KS3 at
  3.5 MHz). Now, like the real machine, it switches at the start of a frame,
  survives turbo changes and is restored from ZSF; 128K and 48K BASIC get
  their own timing. The timing changes only with bit 7 and no user lock,
  bit 3 toggles the lock, bit 7 does not read back. Test program for a KS3:
  `src/tests/next/nrtest` (NextReg readback and line counter).
- **The Next DMA runs with real hardware timing** (based on measurements on
  a KS3, with the 3.02 and 3.03 cores): per byte the read plus write cycle
  length (2/3/4 clocks), with a prescaler at least prescaler × 32 28 MHz
  clocks regardless of CPU speed; in continuous mode the CPU is stopped and
  takes no interrupts, in burst mode with a prescaler it keeps running.
  Until now everything happened instantly, so samples played via DMA (e.g.
  sounds on the DAC) shrank to a click. This applies to the blitter (zxnDDMA)
  too. The DMA port can be read back (status, counter, addresses). Test
  program for the KS3: `src/tests/next/dmatest`.
- **The 28 MHz Next is no longer silent on Windows**: the high quality
  sound clock rate overflowed on Windows (where `long` is 32 bits) when the
  Next ran at 28 MHz, so no samples were made and everything went silent,
  e.g. NXModPlayer. It did not happen up to 14 MHz, nor ever on Linux. The
  Hungarian title of the "Next DAC" window is fixed too.
- **CTC and full hardware IM2 interrupt controller on the Next** (based on
  the VHDL and JNEXT):
  - new **CTC** (Z80 CTC-like 4-channel timer/counter on ports
    0x183B–0x1B3B): timer and counter modes, prescaler 16 and 256, channel
    chaining (a channel reaching zero clocks the next one), interrupt enable
    via NextReg 0xC5;
  - **hardware IM2 mode** (NextReg 0xC0 bit 0): each source (line
    interrupt, CTC channels, ULA) arrives on its own vector with the VHDL
    priority; while a handler runs (until RETI), lower priority sources wait;
  - NextReg **0xC8/0xC9** status bits work (write 1 to clear), as does
    **0x20** (read: status, write: unqualified interrupt); reading 0xC0 also
    shows the CPU interrupt mode;
  - in pulse mode (the default) the CTC raises the usual interrupt.
  This makes e.g. **NXModPlayer** play (it was silent and stuck). Test:
  `src/tests/tbblue_ctc_im2.py` (21 cases). The CTC, IM2 and port DFFD
  state is saved in ZSF snapshots too (new block 200; older ZEsarUX versions
  warn about it but load the snapshot), so the player keeps playing after a
  restore. UART interrupts are still missing.
- **Next paging like the real machine** (based on JNEXT, i.e. the VHDL):
  - the **paging lock** works (bit 5 of port 7FFD, e.g. in 48K BASIC): once
    locked, writes to 7FFD, 1FFD and DFFD do nothing, bit 7 of NextReg 0x08
    unlocks it and reads back as the inverse of the lock;
  - new **port DFFD**: the memory above 128K can also be reached with the
    classic 128K paging (7-bit bank);
  - writing **NextReg 0x8E** no longer clears the shadow screen, lock and
    disk motor bits, and it bypasses the lock; reading it gives the current
    state of the ports (it used to give the last value written);
  - leaving the +3 **all-RAM** mode puts back the selected bank at the top
    16K (it used to be bank 0);
  - writing DFFD does not select an AY register. Test:
    `src/tests/tbblue_paging.py` (31 cases).
- **The cursor keys are keys on the Next** (Caps Shift + 5, 6, 7, 8), like
  on the real machine, whatever joystick type is set. They used to move the
  emulated joystick, and as the Next firmware sets Kempston by default, they
  did not work in 48K/128K BASIC and in programs that only read the
  keyboard. The old behaviour can be enabled for games that only read a
  joystick: Settings → Hardware → Joystick → *Cursor keys as joystick on
  Next*, or `--tbblue-cursor-keys-joystick`.
- **More complete mouse on the Next**: the Kempston mouse (Settings →
  Hardware → Mouse → Kempston Mouse) passes the wheel and the middle button to
  the Next too, like the real Next (bits 7–4 of the buttons port are the wheel
  counter, bit 2 is the middle button). The button swap bit of Next register
  0x0A (left and right button swapped) is followed as well. With the menu open
  the wheel stays with the menu.
- **The AY of the Next is as loud as on the 128K** (high quality sound): all
  three AY chips of the Next are on (TurboSound), and until now each chip was
  divided by the number of chips, so a program using only one chip (for
  example the PLAY of NextBASIC) played at a third of the 128K volume. Now the
  chips are added up, like on the real Next (classic sound unchanged).
- **The DACs of the Next start from the middle value (0x80)**, and go back to
  it on reset too, like on the real Next. Until now they started from 0: the
  unused DACs sat at the lowest value, which gave a hidden offset and a bigger
  click at the first DAC write.
- **No turbo limit in the Next ROM by default**: “Limit turbo on ROM”
  (Settings → Hardware → CPU) is off by default, so `RUN AT 3` of NextBASIC
  really runs at 28 MHz (until now it was limited to 14 MHz in the ROM). A
  saved setting is kept: if the limit was saved before, switch it off once in
  the menu. The `--help` text is fixed too (the default of
  `--tbblue-max-turbo-rom` is 4).
- **The blitter of the Next (zxnDDMA, core 3.03)**: the DMA of the Next has
  the new commands of core 3.03 (on port 0x6B only): 24 bit physical addresses
  (`$D7`, `$DB`), rectangle copy (row length, number of rows, strides: `$E3`,
  `$E7`, `$EB`, `$EF`), a transparent colour (`$F3`), fill (`$F7`), a Layer 2
  X,Y destination in the 256×192 and 320×256 modes, the hidden Layer 2 screen
  (register 0x13), the mode flags (`$DF`), and `$C3` clears them. Written
  after `docs/zxnDDMA/zxnddma.gde` of System/Next 26.11a. The Next therefore
  reports **core 3.03.03** now (3.02.03 before). The transfer, like the DMA of
  ZEsarUX so far, takes no CPU time, so programs that measure it see it faster
  than the real one. The `$CF` (load) command of the DMA now loads the start
  addresses again, like the real machine: without it a transfer repeated with
  only `$CF $87` went on from where the last one ended. The nine zxnDDMA
  example programs of the distribution run. Test:
  `src/tests/tbblue_zxnddma.py`.

### Storage

- **Persistent writes of MMC and IDE images write only the changed sectors**:
  the program remembers which 512 byte sectors the machine wrote, and the
  save every second writes only these at their place in the file (after the
  .hdf header), neighbouring sectors together. Until now every change wrote
  the whole image: with a 2 GB Next card a save or a change of settings meant
  2 GB of writing and a noticeable freeze, now a few kilobytes (a NextBASIC
  SAVE for example 2.5 KB). If the file is missing or smaller than expected,
  the whole image is written as before.
- The warning for images larger than 1 GB says so now: “MMC bigger than 1 GB:
  slower to load and uses as much RAM” (the image is still loaded into memory
  as a whole).

### Upstream

- Merged the upstream state of 2026-12-30 (7 commits): the MIDI recording menu
  (Audio Chip to .mid) closes after starting, stopping or pausing a recording
  and after saving. In the fork, recording still works with the AY player too.
- Merged the upstream state of 2026-12-29 (18 commits): the calculator
  highlights the last operator; the TV settings take effect immediately while
  changing them; better shuffle in the AY player; Turbo Vision style colours;
  reworded Danger Zone warning.
- Merged the upstream state of 2026-12-27 (35 commits): the emulated display
  can also be rendered on the desktop background
  (`--daviddesktop-render-emulated-display`, Spectrum only, off by default;
  very slow with a large window); the emulated display window also resizes on
  50/60 Hz changes; reordered desktop size settings; the AY player moved to
  the top of the Audio menu; "AY Speech" is now "AY Sampled Sounds"; Extra
  Apps have their own icon and the same app cannot be loaded twice; changing
  the memory zone no longer closes the other menus; the compact CPU
  statistics no longer keep stale digits. The AY stereo setting
  stays in the AY mixer.
- Merged the upstream state of 2026-12-19 (38 commits): **the process
  switcher is now the Process Dock** (in Hungarian: *Programdokk*), and apps
  can be pinned to it (right click: *Pin to Process Dock*;
  `--process-switcher-pin-window`): clicking a pinned app opens it even when
  it is not open; Extra Apps: can be loaded on startup (`--extra-app-load`),
  and the open ones are saved with the configuration; Next: Radastan video
  mode (128×96, 16 colours); error message when copying fails in File
  Utilities; ZXInfo browser updated to the new API. The fork's Process Dock
  stays at the bottom right. The Hungarian name of the "immutable" setting
  changed from "rögzítve" to "védett" so it is not confused with pinning.
- Merged the upstream state of 2026-12-14 (36 commits): **ZEsarUX version
  14.0-RC** (the fork now shows as "14.0-RC-hu.1"); on exit you can choose
  whether windows are reopened on start; Extra Apps: the parser got screen,
  mouse, AY volume and memory inspection, and loading an app no longer opens
  the info window; Scorpion: fixed Kempston joystick and TR-DOS ports, no
  crash with TRD disks; TS2068: the EXROM is mirrored in all eight 8 KB
  chunks; TSConf: DAC enabled by default; PCW: fixed audio sample overflow;
  fixed the file selector for custom ROMs; extended FAQ. The AY stereo
  setting stays in the AY mixer.
- Merged the upstream state of 2026-12-07 (19 commits): a grid is shown
  while moving the ZX Desktop icons, new icons and file links go to the
  mouse position, better file type filters; Scorpion: at normal speed each
  opcode fetch is aligned to an even T-state; Extra Apps: audio activity
  callback, key repeat can be disabled. The fork's `pt3` and `vt2`
  extensions stay in the Smart Load filter list.
- Merged the upstream state of 2026-12-02 (11 commits): the two **Extra
  Apps** menu items in the Extras menu (*Extra Apps Info*, *Extra App
  Load*); apps can declare their own window size and title, play tones
  (TONE), and got larger arrays and string handling; fixed saving the window
  geometry.
- Merged the upstream state of 2026-12-01 (23 commits): two new FX display
  effects (*Sphere*, *Fire*), improved *Magnetic Field* and *Pixelate*, the
  effects follow the mouse correctly; **Extra Apps** (experimental, Extras
  menu: small Forth programs in their own window; the interface translated
  to Hungarian too). The effect names stay in English, like the other FX
  effects.
- Merged the upstream state of 2026-11-28 (4 commits): **machine
  description** (*Machine description* in the Debug menu and in the context
  menu of the desktop icons: a short description of the running machine);
  all 75 machine descriptions translated to Hungarian too; the BaseConf text
  mode font as a memory zone in the debugger.
- Merged the upstream state of 2026-11-27 (14 commits): the built-in
  **Next SD card image** (`tbblue.mmc`, 64 MB) is the 26.11a distribution
  (NextZXOS 2.10a, firmware 1.46; it was NextZXOS 2.06H); Linux AppImage and
  Docker build (`--enable-appimage`, `--enable-docker`); when a disk or card
  image cannot be written, the message is "… Disabling persistent write"
  (the fork's sector-by-sector MMC/IDE writing says so too).
- Merged the upstream state of 2026-11-25 (38 commits): **full screen on
  the Next** no longer disables the border (it cannot be disabled there);
  the **light gun and Spectrum Doodler** positions are right on the machine
  picture shown in its own window too (with the fork's scaling, fit to
  window and scrolling); without the ZX Desktop the machine area shows the
  theme background when the picture is in a window; **the screen of any
  machine can be saved to an SCR file**, and ZSF snapshots of non Spectrum
  machines carry an SCR preview (*ZSF save Screen*, `--zsf-no-save-scr`,
  translated to Hungarian too); fixed BMP header; snapshots in RAM on the
  Jupiter Ace, Sam Coupé and Z88 too; cartridge RAM on the Master System;
  MK14 without border; Linux AppImage preparation. The fork's own README is
  unchanged.
- Merged the upstream state of 2026-11-22: simulated real video for the
  **MK14** display, and lower CPU usage while the *Colour Palettes* window is
  open.
- Merged the upstream state of 2026-11-21: **duplicating an icon** in the
  context menu of the desktop icons (*Duplicate icon*, translated to
  Hungarian too), aligning to the grid no longer moves icons above the top
  edge. This also brings in the source changes of the 2026-11-20 merge
  (they were missing from that commit).
- Merged the upstream state of 2026-11-20: the missing characters of the
  vector font (`[ \ ] ^ _ { | } ~`), new screenshots, the DAVID Desktop name
  in the README (the fork's own README is unchanged).
- Merged the upstream state of 2026-11-19: **Next: the hardware IM2 mode
  ULA interrupt** (vector from NR 0xC0, enable from NR 0xC4, and a new
  interrupt only after RETI), the **right edge of the Layer 2 clip window**
  in the 320×256 and 640×256 modes; ATM Turbo snapshots (ZSF) and debugging;
  Covox on the BaseConf machine; **aligning the icons to a grid** on the
  desktop (*Align icons to grid*, translated to Hungarian too).

## v13.1-B1-hu.1 – 2026-11-18

The second release of the fork, based on ZEsarUX 13.1 Beta 1.

### Hungarian user interface

- The new upstream *Emulated Display* settings (the machine picture docked
  to the top left corner or in a window; formerly *Video Output*) in
  Hungarian.
- The translation follows the common glossary of the four forks:
  - *Browse*: Böngészés → **Tallózás** (the windows named browser, e.g.
    Kazettaböngésző, stay);
  - *Cartridge*: cartridge → **kártya**, for ROMs **ROM-kártya** (e.g.
    *Kártya betöltése*, *Kártya kivétele*, *Timex kártya*);
  - the *Display* menu: Kijelző → **Megjelenítés** (hotkey: j; „kijelző”
    meaning the screen stays, e.g. *Emulált kijelző*);
  - *Stop emulation in menus*: megállítás → leállítás; *Autofire*: automata
    tűz → automatikus tűz; *Disabled save settings*: tiltva → kikapcsolva.
- The Transtape *Simulate reset press* menu item and window title are
  „Reset gomb megnyomása” and „Reset gomb” (they were „Újraindító gomb”), to
  match the „OK. Reset gomb megnyomva” text of the window.

### Keyboard

- **Windows keyboard layout also in the menus**: with the option on, the
  menus and the text fields (file names, search, numbers...) get the
  character the system types, like the emulated machine does. On a
  Hungarian keyboard Shift+2 types `"` and AltGr+V types `@` in a file name
  too; accented letters are typed without the accent. Enter, Esc, Backspace,
  the cursor keys, Tab, the F keys and the Ctrl or left Alt combinations
  work as before.

### Virtual keyboard

- **Keyboard pictures drawn again**, with the same drawings as in the
  EightyOne fork: Spectrum 16K/48K, Spectrum+ and 128, +2, +2A/+3, ZX80
  (with INTEGRAL FUNCTIONS under it), ZX81 (TK82C, TK83, CZ1000), Timex
  Sinclair 1000 (its own picture, with the TIMEX name), TS1500, TK85,
  Jupiter Ace, TC2048 and TS2068. They are 1080 pixels wide and drawn at
  that size, so 200% is sharp pixel for pixel. The places of the keys are
  the ones of the tables until now, moved onto the keys of the drawings.
  The 16K shows the picture of the 48K, as in EightyOne. The pictures of
  the Spanish 48+/128, the Inves and the other machines did not change.
- **Five sizes** in the Help menu and with a double click on the title:
  100%, 125%, 150%, 175% and 200% (they were 100, 150 and 200%), as in
  EightyOne.
- On the Spectrum+ and 128 picture the `!` is a little thicker and the `'` a
  little thinner, and the `@` and the `#` are in the font's own proportions
  (they were squeezed and stretched).
- **Amstrad CPC 464 keyboard drawn again** (the CPC 4128 shows it too): a
  drawing instead of the photo, at the same size (1280×490), in the style of
  the EightyOne pictures. The places of the keys are measured on the photo
  and the key table is moved onto them; both parts of the L-shaped ENTER can
  be clicked. The texts are bold, so that they do not blur when the picture
  is made smaller; the small signs (`*` `+` `-` `=` `_` `<` `>`) are of
  normal size.
  Made by `tools/keyboards/cpc464.py`.
- The pictures are made from the drawings of the EightyOne fork
  (`Source/KBPics/svg`) by `tools/keyboards/make_zesarux_keyboards.py`.
- When it is first opened, the window fits the picture at 200%. The new
  pictures are taller for their width than the old ones, so with a window
  size saved earlier there can be an empty band beside the picture; a
  double click on the title fits the window to the picture again.

### Upstream

- Merged the upstream state of 2026-11-18: **ZX Desktop is renamed DAVID
  Desktop** (in the English interface), ATM Turbo memory zones for the
  debugger, small fixes. In the Hungarian interface the name stays **ZX
  Desktop** (Viktor's choice); the translations follow the new English
  texts, so they stay in Hungarian. The fork's own English texts (e.g. the
  help of the machine picture size, the tooltip of the desktop switch button)
  say DAVID Desktop too. The command line options (`--enable-zxdesktop` etc.)
  and the saved settings did not change.
- Merged upstream 13.1 Beta 1 (2026-11-17): **ATM Turbo 1/2 and ATM Turbo
  2+/3 virtual keyboards**, and the fix for the row padding of BMP pictures
  (pictures whose width is not a multiple of four were shown slanted; the
  fork's keyboard scaler now reads them the same way). The program now
  shows its version as 13.1-B1-hu.1. The fork keeps its own keyboard
  scaling (100–200%, any window size, smoothing, stored picture)
  instead of the new upstream integer-factor scaling.

### Sound

- The *High quality sound* setting is gone: the high quality sound is
  always used where it is available (with the SDL2 audio driver, the
  default one and the one on Windows). It was already on by default, and
  there is no reason to go back to the old 8 bit sound. The machines it
  does not make yet still convert their classic sound to it. The
  `--classic-audio` command line option stays for testing, but it is no
  longer saved in the configuration.

### AY music player and AY mixer

- **Pro Tracker 3 modules** (`.pt3`, also Vortex Tracker II text modules:
  `.vt2`) play in the AY player, like the `.ay` files: on the player's own
  thread, on any machine, with title, author, the exact length and where
  the music repeats, fade-out, seeking, the mixer, the audio chip windows
  and `.mid` recording. They can be opened with smart load, added to the
  playlist (also with a folder) and are in the file filters. The player
  comes from the Fuse fork (based on ZXTune). Of a TurboSound module only
  the first chip is heard for now. They need the high quality sound (the
  SDL2 audio driver).
- The **AY mixer** can be opened on every machine (*Audio > AY Mixer*), also
  on those without an AY chip (48K, ZX81...): the AY player plays on any
  machine and its music goes through the mixer.
- The **audio chip windows** (registers, piano, sheet, chip info) can be
  opened also without an AY chip in the machine while the AY player has a
  song; while it has one, they show the chip of the player.
- **Audio Chip to .mid** records the music of the AY player too, also on
  machines without an AY chip: while the player has a song, its chip is
  recorded.

### Window and machine picture

- With the emulated display on a window, the machine picture size no
  longer enlarges the ZX Desktop icons and buttons in the top left corner
  (where the machine picture is): while the display is on a window that
  area is at 100%, and the chosen size comes back when it is docked again.
- **Size of the emulated display on a window** as a setting of its own:
  100%, 125%, 150% or 200% (*Main Window > Size on a window*,
  `--emulated-display-scale`), apart from the docked machine picture size.
  While the display is on a window, the zoom buttons change it and the
  window follows the picture; a larger size is used only if the window
  fits. Sizes that do not give whole pixels are smoothed by *Smooth machine
  picture*.
- With the display on a window, full screen without ZX Desktop stayed black
  (switching ZX Desktop off closed the window, but the display was still
  taken as windowed); now the machine picture fills the screen, and the
  window opens again when leaving full screen.
- The emulated display on a window no longer slows the machine down to half
  speed: it drew the whole picture again on every frame, and the emulation
  fell to half speed (slow typing, lost keys, slow key repeat). Now only the
  changed pixels are drawn.
- The new upstream settings of the windowed emulated display, in Hungarian
  and with the fork's drawing: *Fit image to window* (the picture follows
  the window size, smoothed if *Smooth machine picture* is on), *Keep
  proportions* and *Autoresize* (on a machine change the window follows the
  picture at the chosen size). With fitting, the zoom buttons size the
  window for a 100/125/150/200% picture, and the picture follows it.
- On the Amstrad CPC and the ZX Spectrum Next (TBBlue) the machine picture
  stayed in the top left corner too with the emulated display on a window
  (double picture); now it is only in the window.
- With the display on a window, a machine change (with Autoresize, or the
  zoom buttons) turned the windows above the emulated display, like the
  splash message showing the screen mode, into empty blue boxes; now every
  window is drawn again after the resize.
- Smoothing the machine picture (for sizes that do not give whole pixels,
  like 125%) uses less CPU time: only the machine picture area is
  processed, without copying the whole window picture on every frame.
- Moving the mouse over an open menu no longer slows the machine down: on
  every mouse movement (every change of the selected line) the menu drew the
  whole screen and the whole ZX Desktop again, which brought the machine
  below real speed and made the sound stutter. In multitask mode the screen
  is refreshed on every frame anyway, so this is skipped now.
- Opening and closing the menu, activating a window (clicking its title or
  the machine) and closing a window no longer stall the machine. Each of
  these drew the whole ZX Desktop again, and usually the whole machine
  picture too. Now, on the SDL2 display, the machine layer is always up to
  date, so it is enough to mix the two layers again where the menus were.
  The ZX Desktop is only drawn again when something that changes its look
  has changed (a setting, an icon, a button). The close-all-menus button
  in the top row disappears by putting back the background saved under
  it. A click only draws the frame around the machine again. Drawing menus
  and windows is also faster, as their size is no longer worked out again
  for every pixel.
- More stalls are gone in multitask mode:
  - Closing a menu **tooltip** drew every window again twice, plus the
    whole screen and the whole ZX Desktop. Now only the windows are drawn
    again, once.
  - Menu **hotkeys** and opening the **file selector** no longer draw the
    whole screen and the ZX Desktop again.
  - **Dragging an icon** draws the ZX Desktop again on every mouse movement
    only where the icon was and where it went. The full redraw took about
    25 ms here; now it is about 4 ms.
  - A dropped icon no longer stays where it was dropped if it then goes
    somewhere else.
- The open-window mark under the ZX Desktop icons and the lower buttons
  (drives, tape, disk) are also kept up to date after the menus are closed.

## v13.1-SN-hu.1 – 2026-11-06

First release of the fork.

### Hungarian user interface

- **Hungarian** as a fourth menu language (*Settings > General > Language*,
  `--language hu`): menus, window titles, messages, questions, help texts,
  tooltips, the ZX Desktop buttons, the file selector, the top bar menu and
  the footer.
- Menu hotkeys are letters of the Hungarian words; they follow the letter
  marked in the translation.
- Hungarian accented letters in the menu fonts (ZX Spectrum, AtariTOS and the
  other character sets), with the accents in the same place on every letter.
- Hungarian documentation files (`README_hu`, `Changelog_hu`, `FEATURES_hu`,
  `INCLUDEDTAPES_hu`, `LICENSES_info_hu`).

### Keyboard

- **Windows keyboard layout** (*Settings > Hardware > Keyboard*,
  `--windows-layout`, on Spectrum, ZX80, ZX81, QL and Amstrad CPC with the SDL
  driver): what you type appears on the emulated machine, whatever the layout
  of your keyboard. On a Hungarian keyboard Shift+2 types `"`, AltGr+V types
  `@`, and so on; the needed key combination of the machine is pressed
  automatically (for example Symbol shift+P on the Spectrum, SHIFT+P on the
  ZX81). Symbols that need the extended mode on the Spectrum (`[ ] { } \ | ~ ©`)
  are typed with the right key sequence. Accented vowels are typed without the
  accent; on the QL its own accented letters are used. On the CPC held keys
  repeat and the keypad keeps its own keys. It also works while the virtual
  keyboard window is active.
- **Left Alt as Caps Shift with number keys** (on by default): left Alt + 0–9
  gives Caps Shift + number (EDIT, cursor keys, DELETE...). Neither Alt is
  Symbol shift; Ctrl is.
- **Numeric keypad** on machines without one (Spectrum, ZX80/81...): the
  digits, the decimal point and Enter act as the main keyboard ones; `+ - * /`
  too, and with Num Lock off 2 4 6 8 are the cursor keys.
- **Key repeat on ZX80/81** (option, off by default, `--zx8081-key-repeat`):
  the ROMs of these machines do not repeat keys; with this option a held key
  repeats.
- QL: typing fast no longer makes a key repeat on its own (the repeat delay
  starts again with every new key).
- Windows that pass the keys to the machine also let through the keys that
  only the CPC, the PCW and the SAM have (their keypads, for example).

### Sound

- **High quality sound** (*Settings > Audio > High quality sound*, on by
  default; `--classic-audio` switches it off): 48 kHz, 16 bit, band limited
  sound made the way Fuse makes it. The beeper changes go in at their exact
  T-state (Blip_Buffer from Fuse), the AY chip is generated like in Fuse, and
  the sound goes through the Fuse filters (ULA, 48K speaker, TV). It works on
  the Spectrums, the Amstrad CPC, the ZX80, the ZX81, the QL and with the DACs
  (Specdrum, Covox, Next). A jitter buffer, fading instead of clicks and an
  adaptive rate keep the sound steady.
- The Sinclair and Amstrad Spectrums run at their real frame rate (48K:
  50.08 Hz, 128K/+2/+2A/+3: 50.02 Hz), so speed and pitch match the real
  machines.
- Fixes in the SDL sound output: short sounds (like the key click) were
  sometimes heard twice; the SDL timer ran slowly on Windows (2–3%), which
  caused dropouts; the audio device is really closed when the driver ends.
- The registers of the AY chip are 0 after a reset, as on the real chip.

### AY music player

- **New window layout**: information lines, level meters, rows of buttons,
  and a separate settings list.
- The songs play on a **Z80 and an AY chip of their own, on the sound
  thread**, apart from the emulated machine: the running program goes on and
  its sound is heard together with the music; the song goes on when the
  machine is changed. Amstrad CPC songs are recognised and play this way too,
  without slowing down the CPC.
- **Song lengths are measured** (on a separate Z80, in the background) and
  kept in a file, together with where the music repeats. Songs without a
  known length play for 5 minutes and fade out; songs that repeat fade out at
  the end, like in the Fuse fork.
- **Seeking** ±10 seconds, and a play mode row: *1 song / List / Repeat*.
- Songs without an init routine (INIT = 0) play.
- Volume and stereo settings of the player follow the AY mixer and the output
  volume of the emulator.

### AY mixer

- New **AY mixer** window: stereo mode (ABC, ACB, BAC, BCA, CBA, CAB, mono,
  custom with left/centre/right places), and the volume, panorama and on/off
  switch of each channel; a **main volume** row (the output volume of the
  emulator). Games and the AY player hear these settings. On the Amstrad CPC
  and the ATM Turbo the stereo mode is no longer fixed: the mode chosen in the
  mixer is used.
- **`.mix` files**: the mixer settings can be saved next to a song
  (`Song.mix`, or `Song.3.mix` for song 3 of a file) and loaded automatically
  with it. The format is the same as in the Fuse fork.

### Window, picture size and full screen (SDL2)

- The **main window keeps its size** when the machine, the zoom, the border or
  the footer changes; ZX Desktop fills the rest of the window. The menus,
  icons and texts keep their size on every machine.
- **Machine picture size** 100%, 125%, 150% or 200% (zoom buttons, *Machine
  picture size*, `--machine-scale`); the largest that fits is used. Optional
  **smoothing** for the sizes that do not give whole pixels
  (`--machine-smooth`).
- The main window **remembers its position and size** (and if it was
  maximized); the first start opens it maximized. If the saved place is not
  visible on any display, it opens maximized.
- ZX Desktop: the upper buttons wrap into rows, the lower buttons are on the
  left of the strip below the machine, the icons are rearranged when they
  would be out of place; icons can be dragged to change their order.
- **Full screen** with ZX Desktop (the same layout as the window) or without
  it: then the machine picture **fills the screen** with sharp bilinear
  scaling (even pixels, keeping the aspect ratio).
- The full screen button reacts to every press (it ignored presses for 3
  seconds after a switch).
- New F-key actions: zoom in and out (the machine picture size) and ZX
  Desktop on/off (by default F8, F7 and F9).
- The **process switcher** (in Hungarian: *Ablakváltó*) is kept at the bottom
  right (it was bottom left, where the lower buttons are now), also after
  switching full screen on and off.

### Virtual keyboard

- The keyboard picture is scaled to the window size; three sizes in the Help
  menu: **100%, 150% and 200%** of the original picture; a double click on the
  window title steps between them.
- High resolution keyboard pictures (twice the original size), scaled
  smoothly.
- The picture is scaled once and kept, so pressing keys on the virtual
  keyboard no longer slows down the emulation.

### Windows

- **Settings in `%APPDATA%\ZEsarUX`** (Roaming\ZEsarUX): the configuration
  file, the menu search index, the AY song lengths and the mixer settings.
  Files of earlier versions in the home folder are copied there the first
  time.
- Number dialogs: the slider follows the mouse only while the button is held.
- Cross-build of the Windows version from Linux/WSL with MinGW-w64
  (`src/build-windows-cross.sh`).
