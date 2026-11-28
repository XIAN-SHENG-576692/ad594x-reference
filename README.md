# AD5940/AD5941 offline reference

Use [REFERENCE.md](REFERENCE.md) for firmware bring-up, SPI byte sequences, signal routing, measurement and calibration, and autonomous sequencing. Use [HARDWARE.md](HARDWARE.md) for package pinouts, decoupling, operating limits, and measurement conditions.

Source is Analog Devices Rev. G, February 2026. Page and table numbers are included for provenance. The reference and lookup tables can be used offline. Where the official driver resolves a gap in Rev. G, the guide identifies the driver behavior. [Rev. G datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/ad5940-5941.pdf) · [Analog Devices driver at the reviewed revision](https://github.com/analogdevicesinc/ad5940lib/tree/818c54822ad35c57ec277e1503cd45e9dc4e554f)

## Lookups

| File | Use |
|---|---|
| [registers.tsv](registers.tsv) | Register name, byte address, SPI payload width, whole-register reset, access, subsystem, and source pages. |
| [fields.tsv](fields.tsv) | Inclusive MSB:LSB ranges, unshifted reset codes, field access, setting values, and implementation notes. A comma in the `register` column applies the row to each named register. |
| [de0-resistors.tsv](de0-resistors.tsv) | DE0RESCON code to RLOAD and effective RTIA in ohms from Table 36. The external-RTIA bypass uses a separate setting documented in the guide. |

In field maps, codes are decimal unless prefixed with `0x`. A comma groups codes with the same meaning, `..` describes an inclusive range, and a semicolon delimits choices. Shift field codes by the low bit before combining them with a register value. Empty value cells indicate that the source gives no discrete value map. Treat unlisted encodings in an enumerated field as **not specified** unless a note defines a continuous range or bitmask. An explicit **not specified** also marks an omitted field, reset, or access entry. **Not applicable** reflects the source’s own designation. Access abbreviations cover read (`R`), write (`W`), read/write (`R/W`), write-one-to-clear (`R/W1C`), and self-clearing or write-one action fields (`R/WS`, `R/W1`) as described in the notes.

## Reset and access discrepancies

- Reset cells with `|` preserve competing source values. CALDATLOCK is given as both 0xDE87A5A0 and 0x00000000. Unlock explicitly before calibration writes.
- The following documented whole-register and field defaults disagree. The field total below combines the printed field resets with shifts. Initialize functional fields explicitly and preserve reserved bits unless the documented initialization sequence supplies a complete write value.

| Register | Register reset | Field total | Source pages |
|---|---:|---:|---|
| CHIPID | 0x5502 | 0x5503 | 28 |
| LPDACSW0 | 0x00000000 | 0x0000000C | 32–34 |
| ADCFILTERCON | 0x00000301 | 0x00000300 | 58–59 |
| ADCBUFCON | 0x005F3D00 | 0x00000100 | 58, 64 |
| FIFOCON | 0x00001010 | 0x00001000 | 93–94 |
| CLKEN1 | 0x01C0 | 0x0140 | 132, 134 |
| HSOSCCON | 0x00000034 | 0x0000001C | 132, 135 |

The tables preserve the source register and field access cells independently. Result fields such as ADCDAT, DFTREAL, DFTIMAG, SINC2DAT, and TEMPSENSDAT are read as measurement outputs. Table 38 lists individual CTIA settings, and combined encodings are **not specified** there. The guide covers other operational conflicts and missing details in context.
