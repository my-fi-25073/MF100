# [MF100-Breakable](../../README.md)

## [Layout](../../layouts/MF100-Breakable/README.md)

[![MF100-Breakable layout options](https://cdn.jsdelivr.net/gh/my-fi-25073/MF100@fc6ba55ed7e33b508f4f6dce0a55b9312a5a134a/layouts/MF100-Breakable/multi-layout.png)](../../layouts/MF100-Breakable/multi-layout.json)

One board, four sizes. Keep it whole, or snap it down one block at a time from full size to 60%. On the front, **breakable** is drawn as a neon sign in double lines. The slots and their white borders form two of its uprights: the **k** is the navigation block break line, and the second **b** is the numpad break line. The first **b** and the **k** also cross the F row break line.

## Four sizes

| Size | Remove | Default keys | Board, mm | USB |
| :--- | :--- | :---: | :---: | :--- |
| Full size | Nothing | 108 | 428.1 × 116.6 | USB-C (J3) or JST (J1) |
| TKL | Numpad | 87 | 344.7 × 116.6 | USB-C (J3) or JST (J1) |
| TKL without F row | Numpad, F row | 71 | 344.7 × 93.7 | JST (J1) only |
| 60% | Numpad, F row, navigation block | 61 | 283.7 × 93.7 | JST (J1) only |

Board height excludes the USB-C tab, which extends 7 mm above the F row. One [firmware](../../FirmwareFiles/mf100_breakable/readme.md) covers all four sizes.

> **Removing the F row removes the USB-C port.** From then on, the board connects only through the 4-pin JST SH connector (J1) on the back, using a USB daughterboard. Have one ready before you snap this line. Snapped blocks cannot be reattached.

Fit J3 or J1, and never connect both to a host at the same time.

## Snap order

Always work in this order: **numpad → F row → navigation block**. Stop at the size you want.

1. Unplug USB. Snap the board before you solder switches or mount stabilizers.
2. **Numpad:** break along the vertical slots between the navigation block and the numpad, through the upright of the second **b**.
3. **F row:** break along the horizontal slots below the F row. The USB-C port comes off with it.
4. **Navigation block:** break along the vertical slots to the right of the 60% block.

For each line, support the board you are keeping along the row of small holes, and bend the other block a little at a time until every tab snaps. File the edge smooth, then check that no copper from neighboring holes touches before you plug in USB.

The MCU, the Reset and Boot buttons, and the Caps Lock LED stay on the 60% block. The Esc and Scroll Lock LEDs leave with the F row, and the Num Lock LED leaves with the numpad.

## Render

![MF100-Breakable PCB, front, back and angled views](https://cdn.jsdelivr.net/gh/my-fi-25073/MF100@1822f0e14980fcbbaeaa8ca4af6dd487452570de/images/MF100-Breakable-render.png)
