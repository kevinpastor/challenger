# Challenger

A 35-key gaming keypad powered by ZMK.

## Features

- 35 MX-compatible keys
- Wireless (nice!nano)
- nice!view display, running the [nice!view Elemental](https://github.com/kevinpastor/nice-view-elemental) module
- Hotswap sockets

## Layout

Three layers, switched by holding a thumb key: the second layer accessed with the right thumb key identified as `L_2` for the mirrored right-hand side of QWERTY, and the third layer accessed with the left thumb key identified as `L_3` for the function row, arrows and system keys. Blank cells on the second and third layers are transparent and fall through to the layer below; the blank pinky key on the base layer is intentionally unbound. `PER` is the Period key. `UNLCK` on the third layer (at the Esc position) is the ZMK Studio unlock binding.

### Base Layer

```
      +-----+-----+-----+-----+-----+-----+-----+
      |ESC  |1    |2    |3    |4    |5    |6    |
      +-----+-----+-----+-----+-----+-----+-----+
      |     |Q    |W    |E    |R    |T    |7    |
      +-----+-----+-----+-----+-----+-----+-----+
      |TAB  |A    |S    |D    |F    |G    |8    |
+-----+-----+-----+-----+-----+-----+-----+-----+
|ENTER|SHIFT|Z    |X    |C    |V    |B    |9    |
+-----+-----+-----+-----+-----+-----+-----+-----+
|BSPC |CTRL |ALT  |    +-----+ +-----+ +-----+
+-----+-----+-----+    |L_3  | |L_2  | |SPACE|
                       +-----+ +-----+ +-----+
```

### Second Layer

```
      +-----+-----+-----+-----+-----+-----+-----+
      |GRAVE|     |     |     |     |     |     |
      +-----+-----+-----+-----+-----+-----+-----+
      |[    |P    |O    |I    |U    |Y    |=    |
      +-----+-----+-----+-----+-----+-----+-----+
      |]    |SEMI |L    |K    |J    |H    |-    |
+-----+-----+-----+-----+-----+-----+-----+-----+
|'    |\    |SLASH|PER  |COMMA|M    |N    |0    |
+-----+-----+-----+-----+-----+-----+-----+-----+
|DEL  |     |     |    +-----+ +-----+ +-----+
+-----+-----+-----+    |     | |L_2  | |     |
                       +-----+ +-----+ +-----+
```

### Third Layer

```
      +-----+-----+-----+-----+-----+-----+-----+
      |UNLCK|F1   |F2   |F3   |F4   |F5   |F6   |
      +-----+-----+-----+-----+-----+-----+-----+
      |     |     |UP   |     |     |     |F7   |
      +-----+-----+-----+-----+-----+-----+-----+
      |CAPS |LEFT |DOWN |RIGHT|     |     |F8   |
+-----+-----+-----+-----+-----+-----+-----+-----+
|F9   |     |     |     |F12  |F11  |F10  |F9   |
+-----+-----+-----+-----+-----+-----+-----+-----+
|LGUI |     |     |    +-----+ +-----+ +-----+
+-----+-----+-----+    |L_3  | |     | |     |
                       +-----+ +-----+ +-----+
```

## Bill of Materials

### PCB

| Qty | Part | Description |
|-----|------|-------------|
| 1 | Challenger PCB | |
| 35 | MX switches (of your choice) |  |
| 35 | Kailh MX hot-swap sockets | Switch sockets |
| 35 | 1N4148W diodes | SMD switch diodes |
| 1 | [nice!nano v2](https://nicekeyboards.com/nice-nano/) | Wireless microcontroller |
| 2 | Mill-Max [315-43-112-41-003000](https://www.digikey.ca/en/products/detail/digikey-va/315-43-112-41-003000/4455232) | Female header, 12-pin, microcontroller socket |
| 2 | Mill-Max [350-10-112-00-006000](https://www.digikey.ca/en/products/detail/digikey-va/350-10-112-00-006000/4456133) | Pin header, 12-pin, microcontroller socket |
| 1 | Panasonic [EVQ-PUL02K](https://www.digikey.ca/en/products/detail/panasonic-industry/EVQ-PUL02K/286340) | Tactile switch, as the reset button |
| 1 | Alps Alpine [SSSS811101](https://www.digikey.ca/en/products/detail/alps-alpine/SSSS811101/19529062) | Slide switch, as the power switch |
| 1 | [3.7v 110mAh 301230 LiPo battery](https://www.aliexpress.com/item/1005005348368664.html) | Positive terminal must be on the right side of the connector
| 1 | JST [S2B-PH-K-S](https://www.digikey.ca/en/products/detail/jst-sales-america-inc/S2B-PH-K-S/926626) | Battery connector, 2-pin |

The [EVQ-PUJ02K](https://www.digikey.ca/en/products/detail/panasonic-industry/EVQ-PUJ02K/286338), the [EVQ-PUA02K](https://www.digikey.ca/en/products/detail/panasonic-industry/EVQ-PUA02K/286334), or the [EVQ-PUC02K](https://www.digikey.ca/en/products/detail/panasonic-industry/EVQ-PUC02K/286336) could be used instead for the reset button, since they only differ in operating force or boss (aligning plastic tab on the underside).

The battery connector model number can have a different last letter or no at all (e.g. [S2B-PH-K-K](https://www.digikey.ca/en/products/detail/jst-sales-america-inc/S2B-PH-K-K/27506616), S2B-PH-K-H, [S2B-PH-K](https://www.digikey.ca/en/products/detail/jst-sales-america-inc/S2B-PH-K/28540441)), which only represents its color.

### Case

| Qty | Part | Description |
|-----|------|-------------|
| 1 | Switch plate PCB | |
| 1 | Bottom plate PCB | |
| 4 | M2 x 7 mm standoffs | Case standoffs |
| 8 | M2 x 5 mm screws | Case screws |

M2 x 4 mm screws might be able to be used instead of the M2 x 5 mm screws.

### Display

> The display cover has not been designed yet. Some parts listed are for future reference.

Alternatively, a 128×32 SSD1306 OLED module (I2C, address `0x3c`) fits the same 5-pin socket: connect SDA, SCL, VCC and GND to the socket's MOSI, SCK, VCC and GND pads, leaving CS empty, and build with the `challenger_oled` shield instead of `nice_view_elemental`. The two displays are mutually exclusive because they share the same MCU pins.

| Qty | Part | Description |
|-----|------|-------------|
| 1 | [nice!view](https://nicekeyboards.com/nice-view) | Display |
| 2 | M2 x 10 mm standoffs | Cover standoffs |
| 2 | M2 x 5 mm screws | Cover standoff screws |

M2 x 4 mm screws might be able to be used instead of the M2 x 5 mm screws.

## Build

See the [build guide](https://kebskeebs.com/docs/) for step-by-step assembly instructions.

## Firmware

Built with [ZMK](https://zmk.dev).

## License

[MIT](LICENSE)
