A **data write** occurs when the CPU executes an OUT instruction to the data port (A0=1) to transmit a character.

```
Signal path:

  A1–A7  ──► U11, U12 (74LS85) ──► BDSEL ──┐
  SW3    ──► (comparators)                   │
                                              ▼
  A0=1   ─────────────────────────────── U6 (74LS138) ──► /TDS
  /IO_WR ────────────────────────────────────────────          │
                                                               └──► U2 pin 23 (/TDS = 0): latch TBR

  Altair DO0–DO7 ──────────────────────► U14 (74LS244, always enabled) ──► bDO0–bDO7
                                                                                │
                                                                                └──► U2 TBR1–TBR8
                                                                                       │
                                                                 U2: TBR ──► TSO ──► U1 (MAX232) ──► TXD
```

1. CPU places the character on the Altair **DO** bus (DO0–DO7) and drives write strobes.
2. U11, U12 compare and assert BDSEL; U6 decodes A0=1 with write → **/TDS** active (O5).
3. U14 (permanently enabled) already mirrors DO0–DO7 onto bDO0–7, which connects to U2 TBR1–TBR8.
4. /TDS asserts U2 pin 23 (/TDS) directly → U2 latches TBR from the bDO bus.
5. U2 transfers the character to the transmit shift register and serially transmits via **TSO** at the programmed baud rate.
6. U1 (MAX232) converts TSO (TTL) to RS-232 levels on the **TXD** line.
7. When TBR is emptied, **TBMT** returns high; status bit 7 returns to 0 (TX ready).
