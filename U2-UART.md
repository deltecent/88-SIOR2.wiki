**Function:** Universal Asynchronous Receiver/Transmitter (AY-5-1013 family). Performs parallel-to-serial conversion for transmission and serial-to-parallel conversion for reception. Includes programmable word format (data bits, stop bits, parity), status flags, and tristate data outputs. The COM2502 requires a dual supply: +5V on VCC (pin 1) and **−12V on VGG (pin 2)**. The −12V rail is generated on-board from the Altair −16V supply (see Power Supply). The pin-compatible CMOS Intersil IM6402 runs from +5V only and leaves pin 2 unconnected.

The UART operates at 16× the desired baud rate on its clock inputs.

## Compatible UARTs

This socket accepts any of the standard 40-pin AY-5-1013-pinout UARTs. The only wiring difference between them is the supply on pin 2 (VGG): the older PMOS parts require −12V there, while the later +5V-only (NMOS/CMOS) parts leave pin 2 unconnected. Install jumper **JP2** to enable the on-board −12V supply only for the parts that need it; leave JP2 open for the +5V-only parts.

| UART | −12V jumper (JP2) |
|------|:-----------------:|
| General Instrument AY-5-1012, AY-5-1013A | Required |
| Texas Instruments TMS6011 | Required |
| AMI S1883 | Required |
| SMC COM2502, COM2502H, COM2017 | Required |
| SMC COM8502, COM8017 | Not required (+5V only) |
| Western Digital TR1402, TR1602 | Required |
| Western Digital TR1863, TR1865 | Not required (+5V only) |
| Intersil IM6402 | Not required (+5V only) |

None of these parts require +12V — the dual-supply (PMOS) parts use +5V and −12V only, which is exactly what the board provides. On the +5V-only parts, pin 2 (VGG) is a no-connect, so leave JP2 open to avoid feeding −12V to an unused pin.

## Pin Summary

| Pin | Name | Dir | Description |
|-----|------|-----|-------------|
| 1   | VCC  | In  | +5V supply |
| 2   | VGG  | In  | −12V supply (from on-board −16V→−12V regulator) |
| 3   | GND  | In  | Ground |
| 4   | /RDE | In | Receiver Data Enable (active low): enables RBR outputs onto bDI bus |
| 5–12 | RBR8–RBR1 | Out | Receiver Buffer Register, bits 8–1 (MSB first). Tristate; enabled by /RDE low. Also serve as status word outputs when /SWE low |
| 13  | PE   | Out | Parity Error (high = parity error detected). Tristate; enabled when /SWE (pin 16) is low; connected to bDI2 |
| 14  | FE   | Out | Framing Error (high = invalid stop bit). Tristate; enabled when /SWE (pin 16) is low; connected to bDI3 |
| 15  | OVR  | Out | Overrun Error (high = previous character not read). Tristate; enabled when /SWE (pin 16) is low; connected to bDI4 |
| 16  | /SWE | In | Status Word Enable (active low): enables all status outputs — RBR pins 5–12, PE, FE, OVR pins 13–15, DR, and TBMT. Connected to RDE; goes low on any non-data-read cycle |
| 17  | RC   | In  | Receiver Clock input (16× baud rate) |
| 18  | /RDAV | In | Receiver Data Available (tied to DR, active low, clears DR flag when read) |
| 19  | DR   | Out | Data Ready (high = received character is in RBR, ready to read) |
| 20  | RSI  | In  | Receiver Serial Input (TTL-level serial data in) |
| 21  | MR   | In  | Master Reset (active high; clears all status, disables outputs) |
| 22  | TBMT | Out | Transmitter Buffer Empty (high = TBR can accept new character) |
| 23  | /TDS | In | Transmitter Data Strobe (active low pulse: loads TBR from TBR1–TBR8) |
| 24  | TRE  | Out | Transmitter Register Empty (high = shift register is empty) |
| 25  | TSO  | Out | Transmitter Serial Output (serial data output) |
| 26–33 | TBR1–TBR8 | In | Transmitter Buffer Register inputs, bits 1–8 (LSB first) |
| 34  | CS   | In  | Control Strobe (active high pulse: loads NDB1, NDB2, NSB, NPB, POE into control register) |
| 35  | NPB  | In  | No Parity Bit (high = no parity bit transmitted/checked) |
| 36  | NSB  | In  | Number of Stop Bits (0 = 1 stop bit; 1 = 2 stop bits, or 1.5 for 5-bit words) |
| 37  | NDB2 | In  | Number of Data Bits bit 2 (MSB of word length select) |
| 38  | NDB1 | In  | Number of Data Bits bit 1 (LSB of word length select) |
| 39  | POE  | In  | Parity Odd/Even select (0 = even parity; 1 = odd parity) |
| 40  | TC   | In  | Transmitter Clock input (16× baud rate) |

## Word Length Truth Table (NDB1, NDB2)

| NDB2 | NDB1 | Data Bits |
|------|------|-----------|
|  0   |  0   | 5 bits    |
|  0   |  1   | 6 bits    |
|  1   |  0   | 7 bits    |
|  1   |  1   | 8 bits    |

## Stop Bit Truth Table (NSB)

| NSB | Stop Bits |
|-----|-----------|
| 0   | 1 stop bit |
| 1   | 2 stop bits (1.5 stop bits when word length = 5 data bits) |

## Parity Truth Table (NPB, POE)

NPB selects whether a parity bit is generated/checked; POE selects odd vs. even and is a don't-care when parity is disabled.

| NPB | POE | Parity |
|-----|-----|--------|
| 1   |  X  | No parity bit (disabled) |
| 0   |  0  | Even parity |
| 0   |  1  | Odd parity |

## Status Bit Summary

| Signal | Pin | Meaning when High |
|--------|-----|-------------------|
| DR  | 19 | Data Ready: received character is available in RBR |
| TBMT | 22 | TX Buffer Empty: transmitter is ready to accept a new character |
| TRE | 24 | TX Register Empty: transmitter shift register has finished sending |
| PE  | 13 | Parity Error: last received character had a parity error |
| FE  | 14 | Framing Error: last received character had an invalid stop bit |
| OVR | 15 | Overrun: received character lost (DR was not cleared before next arrived) |
