A **data read** occurs when the CPU executes an IN instruction to the data port (A0=1), after confirming bit 0 = 0 in the status byte.

```
Signal path:

  A1–A7 ──► U11, U12 (74LS85) ──► BDSEL ──┐
  SW3   ──► (comparators)                   │
                                             ▼
  A0=1   ─────────────────────────────── U6 (74LS138) ──► /RDE
  /IO_RD ────────────────────────────────────────────          │
                                                               ├──► U2 pin 4 (/RDE = 0):
                                                               │       RBR1–RBR8 ──► bDI0–bDI7
                                                               │
                                                               └──► U3 Gate D: RDE = NOT(/RDE) = 1
                                                                      U2 pin 16 (/SWE = 1) ── all status high-Z:
                                                                        DR, TBMT, PE, FE, OVR all high-Z
                                                                        U15 Bank B disabled (/OEb = 1)

  /RDE=0 ────────────────────────────── U7 Gate A ──► /DIEN=0 ──► U13 ──► Altair DI0–DI7
```

1. CPU asserts the data port address on A0–A7 (A0=1) and drives read strobes.
2. U11, U12 compare and assert BDSEL; U6 decodes A0=1 with read → **/RDE** active (O3).
3. /RDE asserts U2 pin 4 (/RDE) → U2 enables RBR1–RBR8 outputs onto bDI0–7.
4. U3 Gate D: RDE = NOT(/RDE) = 1 → U2 pin 16 (/SWE) = 1 → all U2 status outputs (DR, TBMT, PE, FE, OVR) go high-Z.
5. U15 Bank B is NOT enabled (/OEb = /SWE = 1).
6. U7 Gate A: /DIEN goes LOW → U13 enabled → drives bDI0–7 (= RBR1–8) onto Altair DI bus.
7. CPU latches the received character.
8. U2's DR flag is cleared automatically when /RDAV (tied to DR) is pulled low at the end of the cycle.

> **Note:** During a data read (RDE=1, /SWE=1), all U2 status outputs are high-Z. bDI0–7 carries RBR receive data only.
