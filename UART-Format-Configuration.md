SW1 (5-position DIP switch) connects to U2 format control pins through resistor network RN1. A control port write (CS high) latches these settings into the UART:

| SW1 Position | UART Pin | Function |
|:------------:|----------|----------|
| 1 | NSB  (pin 36) | Stop bits (0=1, 1=2) |
| 2 | NDB1 (pin 38) | Word length bit 0 |
| 3 | NDB2 (pin 37) | Word length bit 1 |
| 4 | POE  (pin 39) | Parity (0=even, 1=odd) |
| 5 | NPB  (pin 35) | No parity (1=disabled) |
