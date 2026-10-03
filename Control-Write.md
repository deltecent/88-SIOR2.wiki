A **control write** occurs when the CPU executes an OUT instruction to the status/control port address (A0=0). This configures the UART word format and sets or clears the U9 flip-flop outputs that gate the interrupt drive circuitry.

```
Signal path:

  A1–A7  ──► U11, U12 (74LS85) ──► BDSEL ──┐
  SW3    ──► (comparators)                   │
                                              ▼
  A0=0   ─────────────────────────────── U6 (74LS138) ──► /CTL
  /IO_WR ────────────────────────────────────────────          │
                                                               └──► U15 Bank A: NOT(/CTL) = CTL
                                                                       CTL ──► U2 pin 34 (CS = 1)
                                                                              U2 latches SW1 format

  (U14 is permanently enabled; the bDO bus already mirrors Altair DO0–DO7)

  Altair DO0 ──► U15 Bank A ──► /D0 ──► U8 Gate A: NAND(CTL, /D0) ──► /CLR_IN  ──► U9 FF1 /R
  Altair DO0 ──────────────────────► U8 Gate D: NAND(CTL,  DO0) ──► /SET_IN  ──► U9 FF1 /S
  Altair DO1 ──► U15 Bank A ──► /D1 ──► U8 Gate C: NAND(CTL, /D1) ──► /CLR_OUT ──► U9 FF2 /R
  Altair DO1 ──────────────────────► U8 Gate B: NAND(CTL,  DO1) ──► /SET_OUT ──► U9 FF2 /S
```

1. CPU places the control word on the Altair **DO** bus and drives write strobes.
2. U6 decodes A0=0 with write → **/CTL** active (O4).
3. U15 Bank A, buffer 3: inverts /CTL → **CTL** (active high) → U2 pin 34 (CS).
4. U2 CS high → UART latches the format control bits from SW1 pins (NDB1, NDB2, NSB, NPB, POE).

**Simultaneously**, DO0 and DO1 gate U8 NAND outputs to drive /S and /R on U9:

| DO bus | Signal | NAND Gate | Output |
|--------|--------|-----------|--------|
| D0 = 1 | CTL AND DO0 | U8 Gate D | /SET_IN low → U9 FF1 /S |
| D0 = 0 | CTL AND /D0 | U8 Gate A | /CLR_IN low → U9 FF1 /R |
| D1 = 1 | CTL AND DO1 | U8 Gate B | /SET_OUT low → U9 FF2 /S |
| D1 = 0 | CTL AND /D1 | U8 Gate C | /CLR_OUT low → U9 FF2 /R |

**Interrupt enable/disable (DO0 and DO1):**

| DO0 | DO1 | Input (RX) Interrupt | Output (TX) Interrupt |
|:---:|:---:|----------------------|-----------------------|
|  0  |  0  | Disabled             | Disabled              |
|  1  |  0  | Enabled              | Disabled              |
|  0  |  1  | Disabled             | Enabled               |
|  1  |  1  | Enabled              | Enabled               |

To enable the input interrupt and disable the output interrupt, write 0x01 (D0=1, D1=0) to the control port. Bits D2–D7 are don't-care for interrupt control.
