A **status read** occurs when the CPU executes an IN instruction to the status/control port address (A0=0).

```
Signal path:

  A1–A7 ──► U11, U12 (74LS85) ──► BDSEL ──┐
  SW3   ──► (comparators)                   │
                                             ▼
  A0=0   ─────────────────────────────── U6 (74LS138) ──► /SWE
  /IO_RD ────────────────────────────────────────────          │
                                                               ├──► U15 Bank B (/OEb = 0):
                                                               │       DR   ──► NOT(DR)   = bDI0
                                                               │       TBMT ──► NOT(TBMT) = bDI7
                                                               │
                                                               └──► U3 Gate D: RDE = NOT(/RDE) = 0
                                                                      U2 pin 16 (/SWE = 0) ── all status enabled:
                                                                        PE  (pin 13) ──► bDI2
                                                                        FE  (pin 14) ──► bDI3
                                                                        OVR (pin 15) ──► bDI4
                                                                        status word  ──► bDI1, bDI5, bDI6

  /SWE=0 ────────────────────────────── U7 Gate A ──► /DIEN=0 ──► U13 ──► Altair DI0–DI7
```

1. CPU asserts the I/O address on A0–A7 and drives read strobes onto the Altair bus.
2. U11, U12 compare A1–A7 with SW3; if equal, **BDSEL** goes high.
3. U6 decodes A0=0 with read active → asserts **/SWE** (O2, active low).
4. /SWE enables **U15 Bank B**: NOT(DR) → bDI0; NOT(TBMT) → bDI7.
5. U3 Gate D derives **RDE=0** (not a data-port read) → U2 pin 16 (/SWE) = 0 → U2 enables all status outputs: status word on pins 5–12, PE (pin 13), FE (pin 14), OVR (pin 15), DR (pin 19), and TBMT (pin 22).
6. U7 Gate A: /DIEN = AND(/SWE, /RDE) → goes LOW → **U13** is enabled.
7. U13 drives bDI0–7 onto Altair **DI** bus (DI0–DI7).
8. CPU latches the status byte.

**Status byte bit assignments (on Altair DI bus):**

| DI Bit | Source | Logic |
|--------|--------|-------|
| 0 | U15 Bank B: NOT(DR) | **0 = data ready** (DR high); 1 = no data |
| 1 | U2 status word (bit unused) | — |
| 2 | U2 pin 13: PE (enabled by /SWE) | 0 = no parity error; **1 = parity error** |
| 3 | U2 pin 14: FE (enabled by /SWE) | 0 = no framing error; **1 = framing error** |
| 4 | U2 pin 15: OVR (enabled by /SWE) | 0 = no overrun; **1 = overrun** |
| 5 | U2 status word (TBMT) | — |
| 6 | U2 status word (DR) | — |
| 7 | U15 Bank B: NOT(TBMT) | **0 = TX ready** (TBMT high); 1 = TX busy |

Software polls bit 0 = 0 for receive ready, bit 7 = 0 for transmit ready, bits 2, 3, 4 for error conditions.
