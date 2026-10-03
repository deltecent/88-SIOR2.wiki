| Signal | Source | Destination | Description |
|--------|--------|-------------|-------------|
| CLK | SW2 output | U2 RC, U2 TC | Selected baud rate clock (16× baud) |
| RSI | U1 R1OUT | U2 pin 20 | TTL receive data from MAX232 |
| TSO | U2 pin 25 | U1 T1IN | TTL transmit data to MAX232 |
| TXD | U1 T1OUT | J2, J3, J4, J5 | RS-232 transmit line |
| RXD | J2, J3, J4, J5 | U1 R1IN | RS-232 receive line |
| TBMT | U2 pin 22 | U15 Bank B (pin 12), U10 Gate B (pin 4) | TX buffer empty flag |
| DR | U2 pin 19 | U15 Bank B (pin 14), U10 Gate A (pin 1) | Received data ready flag |
| /SWE | U6 O2 (pin 13) | U15 OEb, U7 Gate A | Decoded status read strobe (active low) |
| /RDE | U6 O3 (pin 12) | U2 pin 4, U7 Gate A, U3 Gate D | Decoded data read strobe (active low) |
| RDE | U3 Gate D | U2 pin 16 (/SWE) | Active-high data read signal = NOT(/RDE) |
| /CTL | U6 O4 (pin 11) | U15 Bank A I3 | Decoded control write strobe (active low) |
| /TDS | U6 O5 (pin 10) | U2 pin 23 | Decoded data write strobe (active low) |
| CTL | U15 Bank A O3 (pin 7) | U2 pin 34 (CS), U8 | Active-high control strobe |
| /pWR | CPU (bus pin 77) | U16 Gate A inputs (pins 1, 2) | Processor write strobe (active low); CPU control signal |
| pWR | U16 Gate A (pin 3) | U16 Gate B input (pin 4) | Intermediate active-high write signal = NOT(/pWR) |
| sOUT | CPU (bus pin 45) | U16 Gate B input (pin 5) | Processor output-cycle status (active high); CPU status signal |
| /IO_WR | U16 Gate B (pin 6) | U6 pin 2 | I/O write strobe: low when pWR and sOUT both active |
| pDBIN | CPU (bus pin 78) | U16 Gate D input (pin 12) | Processor data-bus-in strobe (active high); CPU control signal |
| sINP | CPU (bus pin 46) | U16 Gate D input (pin 13) | Processor input-cycle status (active high); CPU status signal |
| /IO_RD | U16 Gate D (pin 11) | U6 pin 3 | I/O read strobe: low when pDBIN and sINP both active |
| /POC | Altair bus (pin 99) | U16 Gate C inputs (pins 9, 10) | Bus power-on-clear (active low); system reset at power-up |
| /D0 | U15 Bank A O1 (pin 3) | U8 Gates A, D | NOT(DO0) |
| /D1 | U15 Bank A O2 (pin 5) | U8 Gates B, C | NOT(DO1) |
| /DIEN | U7 Gate A (pin 3) | U13 OEa, OEb | DI bus enable: low during any read |
| BDSEL | U12 Oa=b (pin 6) | U6 E3 (pin 6) | Board address match (active high) |
| bDI0–7 | U2 RBR, status, U15 Bank B | U13 inputs | Board-side DI bus |
| bDO0–7 | U14 outputs | U2 TBR1–TBR8 | Board-side DO bus |
| B110–B19200 | U4, U5 outputs | SW2 inputs | Available baud rate clocks |
| POC | U16 Gate C output (pin 8) | U2 pin 21 (MR) | Active-high master reset; NOT(/POC) |
| Q1 | U9 FF1 Q (pin 5) | U10 Gate A (pin 2) | RX interrupt enable latch |
| Q2 | U9 FF2 Q (pin 9) | U10 Gate B (pin 5) | TX interrupt enable latch |
| /IN_INT | U10 Gate A (pin 3) | JP3, U10 Gate C | RX interrupt request: low when DR and Q1 both high |
| /OUT_INT | U10 Gate B (pin 6) | JP5, U10 Gate C | TX interrupt request: low when TBMT and Q2 both high |
| /BH_INT | U10 Gate D (pin 11) | JP4 | Combined interrupt request: low when either /IN_INT or /OUT_INT active |
| /VI0–/VI7 | JP3, JP4, JP5 | Altair bus (pins 4–11) | Vectored interrupt outputs (active low) |
| /pINT | JP3, JP4, JP5 | CPU (Altair bus pin 73) | Processor interrupt request (active low) |
| −16V | Altair bus (pin 52) | JP2 → R1 | Unregulated negative rail for −12V generation |
| −12V | D1/R1/C24 node | U2 pin 2 (VGG) | On-board −12V supply for UART (12V zener regulated) |
| R1 | JP2-B node | −12V node | 130Ω series resistor in the −12V zener regulator |
| D1 | −12V node | GND | 12V zener; clamps the −12V rail |
