# MF100-Full

**Build `default` or `via` for the current PCB.** Both use the same initial keymap and STM32F072CBT6 with the STM32 DFU bootloader. The matrix is 6 × 22, COL2ROW. USB VID 0x4D46 and PID 0x464C encode MF and FL.

| Signal | GPIO, in order |
| --- | --- |
| ROW0 to ROW5 | PA15, PB3, PB4, PA2, PA0, PA1 |
| COL0 to COL10 | PA7, PA6, PA5, PA4, PA3, PA9, PA8, PB15, PB14, PB13, PB12 |
| COL11 to COL21 | PB11, PB10, PB2, PB1, PF1, PB8, PC13, PC14, PB7, PB6, PB5 |
| Num Lock, Caps Lock, Scroll Lock LED | PF0, PB0, PB9 |
| Esc LED | PA10 |

All LEDs are active high. The Esc LED indicates a non-base layer. PF0 and PF1 are used as GPIO, so there is no external crystal and the internal 48 MHz clock is synchronized to USB. PA13 and PA14 (SWD) and PC15 are unused.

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

Link this folder to `keyboards/myfi/mf100_full/` in QMK Userspace.

```sh
qmk compile -kb myfi/mf100_full -km default
qmk compile -kb myfi/mf100_full -km via
```

Use the `via` build with the [via.json](via.json) in this folder. For hardware DFU, hold Boot while pressing and releasing Reset, then release Boot.
