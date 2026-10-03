The Altair bus carries an 8-bit I/O address (A0–A7) during IN and OUT instructions.

1. **U11, U12 (74LS85 cascade):** Compare address bits **A1–A7** against the value programmed on SW3 (7-position DIP switch). U11 compares A1–A4 vs SA1–SA4 (lower bits); U12 compares A5–A7 vs SA5–SA7 (upper bits). U11's equal output feeds U12's cascade input; U12's final A=B output asserts **BDSEL** (Board Select, active high). A0 is not part of this comparison.

2. **U6 (74LS138):** With BDSEL active as the G1 enable, U6 decodes A0, /IO_WR, and /IO_RD to produce exactly **four** port-select outputs:
   - **A0=0, reading:** /SWE (status read)
   - **A0=1, reading:** /RDE (data read)
   - **A0=0, writing:** /CTL (control write)
   - **A0=1, writing:** /TDS (data write)

**SW3 Port Address Configuration:**

SW3 sets address bits A1–A7 for the board's base address (A0 is always 0 at the base). Switch positions map as follows:

| SW3 Position | Address Bit |
|:------------:|-------------|
| 1 (pin 8)    | SA1 (A1)   |
| 2 (pin 9)    | SA2 (A2)   |
| 3 (pin 10)   | SA3 (A3)   |
| 4 (pin 11)   | SA4 (A4)   |
| 5 (pin 12)   | SA5 (A5)   |
| 6 (pin 13)   | SA6 (A6)   |
| 7 (pin 14)   | SA7 (A7)   |

SW3 selects any **even** base address from 0x00 to 0xFE (octal 000–376). The status/control port is always at the even address; the data port is at the next odd address (base + 1). A typical configuration with all switches closed places the card at port 0x00 (status/control at 0x00, data at 0x01), matching the original MITS Altair SIO.
