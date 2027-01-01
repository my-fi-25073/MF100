# MF100-Breakable

**Build `default` or `via` for the current PCB.** Both use the same initial keymap and STM32F072CBT6 with the STM32 DFU bootloader. The matrix is 6 × 22, COL2ROW. USB VID 0x4D46 and PID 0x4252 encode MF and BR.

| Signal | GPIO, in order |
| --- | --- |
| ROW0 to ROW5 | PB13, PA8, PB14, PB1, PB0, PA7 |
| COL0 to COL10 | PB10, PA10, PF1, PF0, PC15, PC14, PC13, PB9, PB8, PB7, PB6 |
| COL11 to COL21 | PB5, PB4, PB3, PA15, PA0, PA1, PA2, PA3, PA4, PA5, PA6 |
| Num Lock, Caps Lock, Scroll Lock LED | PA9, PB2, PB15 |
| Esc LED | PB11 |

All LEDs are active high. The Esc LED indicates a non-base layer. PF0, PF1, PC14 and PC15 are used as GPIO, so there is no external crystal and the internal 48 MHz clock is synchronized to USB. PA13 and PA14 (SWD) and PB12 are unused.

## Snapped sizes

One firmware covers all four sizes. Keys that were snapped off simply send nothing, so no reflash or keymap change is needed. The numpad carries the Num Lock LED; the F row carries the Esc and Scroll Lock LEDs. Caps Lock stays on the 60% piece.

## Layout

The 125 switch positions use 115 distinct addresses. Alternative positions that share space are mutually exclusive, so fit only one. Select the installed keys in VIA under Layouts.

| VIA option | Default | Alternative |
| --- | --- | --- |
| Backspace | 2U | 1U + 1U |
| Enter | ANSI | ISO |
| Caps Lock | Full 1.75U | Stepped |
| Left Shift | 2.25U | 1.25U + 1U |
| Right Shift | 2.75U | 1.75U + 1U |
| Numpad Plus | 2U | 1U + 1U |
| Numpad Enter | 2U | 1U + 1U |
| Numpad 0 | 2U | 1U + 1U |
| Bottom Row | 6U Space + 1.5U + 1U + 1U + 1.5U | 7U Space + 1.5U + 1U + 1.5U |

The default layout has 108 keys. Other combinations have 107 to 114 keys.

## Keymap

- Four keys above the numpad: Calculator, Mute, Volume down, Volume up
- Right of Space: Win, Alt, Fn, Ctrl with 6U Space, or Alt, Fn, Ctrl with 7U Space
- Fn + B: enter DFU
- Split Backspace: `\` on the left, Backspace on the right
- Split Shift, Numpad Plus, Numpad Enter and Numpad 0: the same key on both halves

The key next to the ISO left Shift is Shift by default. To change it, assign `KC_NUBS` to address `4,1` in VIA.

## Build

Link this folder to `keyboards/myfi/mf100_breakable/` in QMK Userspace.

```sh
qmk compile -kb myfi/mf100_breakable -km default
qmk compile -kb myfi/mf100_breakable -km via
```

Use the `via` build with the [via.json](via.json) in this folder. For hardware DFU, hold Boot while pressing and releasing Reset, then release Boot.
