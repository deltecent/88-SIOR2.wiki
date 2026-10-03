# SIOA-REV-2 / 88-SIOR2 Wiki

The SIOA-REV-2 (Serial I/O Adapter, Revision 2) is an Altair bus peripheral card designed for MITS Altair 8800 and compatible systems. It provides one full-duplex RS-232 serial port with:

- Programmable baud rates from 110 to 19,200 baud (via 8-position DIP switch)
- Programmable word format: 5–8 data bits, 1–2 stop bits, odd/even/no parity (via 5-position DIP switch)
- Configurable I/O port address (via 7-position DIP switch)
- Interrupt-driven operation with selectable interrupt vector (VI0–VI7)
- RS-232 DCE and DTE connectors (DB25 and DE9) plus an FTDI-compatible 6-pin TTL header
- On-board +5V regulation from the Altair +8V supply, plus −12V generation from the Altair −16V supply for the UART negative rail

The board interfaces to the Altair (S-100) bus through the 100-pin edge connector. The CPU (8080 or Z80) communicates with the card using two I/O port addresses: one for data and one for status/control.

## Project Resources

The SIOA-REV-2 project is hosted on GitHub at **https://github.com/deltecent/88-SIOR2**.

- **Test programs** — software for verifying board operation
- **Wiki** — this documentation
- **Issue tracker** — report bugs or request improvements
- **Design files** — KiCad schematic, PCB and Gerbers, plus the PDF Technical Reference, are in the [sioa-rev-2 repository](https://github.com/deltecent/sioa-rev-2)

## Contents

### Getting started
- [[Power Supply|Power-Supply]]
- [[DIP Switches|DIP-Switches]] — baud rate (SW2), port address (SW3), word format (SW1)
- [[Jumpers|Jumpers]] and [[Connectors|Connectors]]
- [[Compatible UARTs|U2-UART]]

### Functional operation
- [[Baud Rate Generation|Baud-Rate-Generation]]
- [[Port Address Decode|Port-Address-Decode]]
- [[UART Format Configuration|UART-Format-Configuration]]

### Bus operation
- [[Status Read|Status-Read]]
- [[Control Write|Control-Write]]
- [[Data Read|Data-Read]]
- [[Data Write|Data-Write]]
- [[Interrupts]]

### IC descriptions
See the sidebar for every IC, or start with [[U2 UART|U2-UART]] and [[U1 MAX232|U1-MAX232]].

### Reference
- [[Signal Reference|Signal-Reference]]
- [[Bill of Materials|Bill-of-Materials]]
