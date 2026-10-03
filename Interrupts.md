The SIOA board drives /pINT or a selected /VI line on the Altair bus active-low. The interrupt requests are produced by U10, which qualifies the U9 interrupt-enable latches with the live UART status flags. Each request is then routed to a target bus line through one of three jumper headers (JP3, JP4, JP5).

## Signal Path

```
  U9 FF1 Q (RX enable) ──► U10 Gate A: NAND(DR, Q1)   ──► /IN_INT  ──► JP3 (IN)
  U9 FF2 Q (TX enable) ──► U10 Gate B: NAND(TBMT, Q2) ──► /OUT_INT ──► JP5 (OUT)

  /IN_INT, /OUT_INT ──► U10 Gates C, D ──► /BH_INT (= /IN_INT AND /OUT_INT) ──► JP4 (BOTH)

  JP3 / JP4 / JP5 ──► selected /VI0–/VI7 or /pINT line ──► Altair bus
```

- **/IN_INT** asserts (low) when a received character is ready (DR=1) and the RX interrupt is enabled.
- **/OUT_INT** asserts (low) when the transmitter is ready (TBMT=1) and the TX interrupt is enabled.
- **/BH_INT** is the combined request — it asserts when either /IN_INT or /OUT_INT is active.

## Jumper Selection

Each jumper is a 2×9 header. One column carries the interrupt-request signal; the other column exposes the nine possible targets — /VI0 through /VI7 and /pINT (pins 17–18). A shunt connects the request to exactly one target.

| Jumper | Request | Altair Line Driven |
|--------|---------|--------------------|
| JP3 (IN)   | /IN_INT  | one of /VI0–/VI7 or /pINT (RX source) |
| JP4 (BOTH) | /BH_INT  | one of /VI0–/VI7 or /pINT (combined source) |
| JP5 (OUT)  | /OUT_INT | one of /VI0–/VI7 or /pINT (TX source) |

## Priority Assignment

The /VI lines connect to the 88-VI Vectored Interrupt Board. Priority levels 0–7 correspond to /VI0–/VI7, with **0 being the lowest priority and 7 the highest**.

The three jumpers allow two interrupt priority configurations:

- **Separate priorities** — Install a shunt on JP3 (IN) and a separate shunt on JP5 (OUT). The receive and transmit interrupts are routed to different /VI lines, giving each a distinct priority level on the 88-VI interrupt controller.
- **Single shared priority** — Install a single shunt on JP4 (BOTH). The receive and transmit interrupts are combined onto one /VI line and share a single priority level.

## Non-Vectored Interrupt (/pINT)

If the 88-VI vectored interrupt board is not present, place the shunt on the **/pINT** position (pins 17–18) of the desired jumper — JP3 (IN), JP4 (BOTH), or JP5 (OUT) — to drive the processor's interrupt line (/pINT, Altair pin 73) directly. This generates a single non-vectored interrupt to the CPU.

When using /pINT, the processor jumps immediately to octal location 70 (0x38) on interrupt. Place the interrupt service routine in locations **70–77 octal (0x38–0x3F)**.

## Power-On Clear (POC)

U16 Gate C: NAND(/POC, /POC) = NOT(/POC) → **POC** (active high) drives U2 pin 21 (MR, Master Reset) high briefly at power-up to:

- Clear all UART status flags
- Reset the receiver and transmitter
- Ensure a known state before software initialization

The /POC signal is the Altair bus Power-On Clear line (bus pin 99), driven low briefly at power-up by the host system (front panel / power-on reset circuitry). The board receives it on pin 99 and uses it to reset the UART; it is not generated on the card.
